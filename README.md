# 🏕️ CampOn - Full-Stack Campground Review Platform

 ![Node.js](https://img.shields.io/badge/Node.js-16%2B-green) ![MongoDB](https://img.shields.io/badge/MongoDB-5.0%2B-green) ![Express](https://img.shields.io/badge/Express-4.18-blue) 

> **A production-grade campground discovery and review platform built with modern web technologies, enterprise-level security, and scalable architecture.**

## 🎯 **Project Overview**

CampOn is a comprehensive full-stack web application that allows users to discover, review, and share campgrounds. Built with Node.js, Express, and MongoDB, this platform demonstrates advanced web development concepts including authentication, authorization, file uploads, real-time maps, and robust security implementations.



---

## ⚡ **Key Technical Achievements**

### 🛡️ **Enterprise-Grade Security**
- **XSS Protection** - HTML sanitization with JOI schemas
- **MongoDB Injection Prevention** - Express-mongo-sanitize integration
- **Content Security Policy** - Helmet.js with custom CSP configurations
- **Session Security** - Secure cookie configurations with HttpOnly flags
- **Input Validation** - Multi-layer validation with JOI schemas
- **Rate Limiting** - Protection against brute force attacks

### 🏗️ **Advanced Architecture**
- **Modular Routing** - Express Router with organized route separation
- **MVC Pattern** - Controllers, models, and views separation
- **Middleware Chain** - Custom authentication and authorization middleware
- **Error Handling** - Centralized error management with custom error classes
- **Database Relationships** - Complex MongoDB relationships with Mongoose

### 📊 **Schema Validation & Data Integrity**
- **JOI Validation Schemas** - Server-side validation for all data inputs
- **Mongoose Schema Design** - Robust data modeling with virtual properties
- **File Upload Validation** - Multer middleware with size and type restrictions
- **GeoJSON Integration** - Location data with proper geographic indexing

---

## 🎯 **Core Features**

### 🔐 **Authentication & Authorization**
```javascript
✅ Passport.js Integration - Local strategy with session management
✅ User Registration/Login - Secure password hashing with bcrypt
✅ Route Protection - isLoggedIn middleware for protected resources
✅ Authorization Control - Owner-based permissions for CRUD operations
✅ Session Management - Express-session with Redis store capability
✅ Flash Messaging - User feedback with connect-flash
```

### 🏕️ **Campground Management**
```javascript
✅ Full CRUD Operations - Create, Read, Update, Delete campgrounds
✅ Image Upload System - Multiple image support with Cloudinary
✅ Location Services - Geocoding with MapBox/MapTiler integration
✅ Interactive Maps - Cluster maps with custom popups
✅ Search & Filter - Advanced filtering by location, price, rating
✅ Responsive Design - Mobile-first Bootstrap 5 implementation
```

### ⭐ **Review System**
```javascript
✅ Star Rating System - 1-5 star ratings with visual components
✅ Review CRUD - Full review management with ownership validation
✅ Average Ratings - Calculated campground ratings
✅ Review Authorization - Users can only edit/delete own reviews
✅ Review Validation - JOI schemas for review content validation
```

### 🗺️ **Maps & Location**
```javascript
✅ Interactive Maps - MapBox/MapTiler integration
✅ Geocoding Service - Address to coordinates conversion
✅ Cluster Mapping - Multiple campgrounds with clustering
✅ Custom Markers - Styled map markers with popups
✅ Location Search - Geographic-based campground discovery
```

---

## 🛠️ **Technical Stack**

### **Backend Architecture**
| Technology | Purpose | Implementation |
|------------|---------|----------------|
| **Node.js** | Runtime Environment | Server-side JavaScript execution |
| **Express.js** | Web Framework | RESTful API with middleware architecture |
| **MongoDB** | Database | Document-based data storage with indexing |
| **Mongoose** | ODM | Schema modeling with validation and relationships |

### **Authentication & Security**
| Technology | Purpose | Implementation |
|------------|---------|----------------|
| **Passport.js** | Authentication | Local strategy with session serialization |
| **JOI** | Validation | Server-side schema validation for all inputs |
| **Helmet.js** | Security Headers | CSP, XSS protection, security headers |
| **Express-mongo-sanitize** | Injection Prevention | MongoDB injection attack prevention |

### **File Upload & Storage**
| Technology | Purpose | Implementation |
|------------|---------|----------------|
| **Multer** | File Processing | Multipart form data handling |
| **Cloudinary** | Cloud Storage | Image upload, transformation, and CDN |
| **Sharp** | Image Processing | Image optimization and resizing |

### **Frontend & UI**
| Technology | Purpose | Implementation |
|------------|---------|----------------|
| **EJS** | Templating | Server-side rendering with layouts |
| **Bootstrap 5** | CSS Framework | Responsive design components |
| **MapBox API** | Maps Integration | Interactive maps with clustering |

---

## 📋 **Advanced Implementation Details**

### 🔧 **Express Router Architecture**
```javascript
// Modular route organization
app.use('/', userRoutes);              // Authentication routes
app.use('/campgrounds', campgroundRoutes);  // Campground CRUD
app.use('/campgrounds/:id/reviews', reviewRoutes);  // Nested review routes

// Route-level middleware implementation
router.use(isLoggedIn);  // Protect all routes in this router
router.get('/:id', validateObjectId, showCampground);
```

### 🛡️ **JOI Validation Schemas**
```javascript
// Comprehensive input validation
const campgroundSchema = Joi.object({
    campground: Joi.object({
        title: Joi.string().required().min(3).max(50),
        price: Joi.number().required().min(0),
        location: Joi.string().required(),
        description: Joi.string().required().min(10)
    }).required(),
    deleteImages: Joi.array()
});

// Server-side validation middleware
const validateCampground = (req, res, next) => {
    const { error } = campgroundSchema.validate(req.body);
    if (error) {
        const msg = error.details.map(el => el.message).join(',');
        throw new ExpressError(msg, 400);
    }
    next();
};
```

### 🗄️ **Database Schema Design**
```javascript
// Complex relationships with virtual properties
const campgroundSchema = new Schema({
    title: String,
    images: [imageSchema],
    geometry: {
        type: { type: String, enum: ['Point'], required: true },
        coordinates: { type: [Number], required: true }
    },
    author: { type: Schema.Types.ObjectId, ref: 'User' },
    reviews: [{ type: Schema.Types.ObjectId, ref: 'Review' }]
});

// Virtual properties for computed values
campgroundSchema.virtual('properties.popUpMarkup').get(function () {
    return `<strong><a href="/campgrounds/${this._id}">${this.title}</a></strong>`;
});

// Middleware for cascade deletions
campgroundSchema.post('findOneAndDelete', async function (doc) {
    if (doc) {
        await Review.deleteMany({ _id: { $in: doc.reviews } });
    }
});
```

### 🔐 **Security Implementation**
```javascript
// Multi-layer security configuration
app.use(helmet({
    contentSecurityPolicy: {
        directives: {
            defaultSrc: [],
            connectSrc: ["'self'", ...connectSrcUrls],
            scriptSrc: ["'unsafe-inline'", "'self'", ...scriptSrcUrls],
            styleSrc: ["'self'", "'unsafe-inline'", ...styleSrcUrls],
            workerSrc: ["'self'", "blob:"],
            objectSrc: [],
            imgSrc: ["'self'", "blob:", "data:", "https://res.cloudinary.com/"],
            fontSrc: ["'self'"]
        }
    }
}));

// Input sanitization
app.use(mongoSanitize());
app.use(xss());
```

---

## 🚀 **Installation & Setup**

### **Prerequisites**
```bash
Node.js (v16+)
MongoDB (v5.0+)
Cloudinary Account
MapBox/MapTiler API Key
```

### **Quick Start**
```bash
# Clone the repository
git clone https://github.com/yourusername/campon.git
cd campon

# Install dependencies
npm install

# Environment Configuration
cp .env.example .env
# Add your API keys and database URL

# Seed the database
node seeds/index.js

# Start development server
npm run dev
```

### **Environment Variables**
```env
DATABASE_URL=mongodb://localhost:27017/campon
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_KEY=your_api_key
CLOUDINARY_SECRET=your_api_secret
MAPBOX_TOKEN=your_mapbox_token
SESSION_SECRET=your_session_secret
```

---

## 📊 **Performance & Optimization**

### **Database Optimization**
- **Indexing Strategy** - Compound indexes for location-based queries
- **Aggregation Pipelines** - Efficient data processing for analytics
- **Pagination Implementation** - Server-side pagination for large datasets
- **Query Optimization** - Populate strategies and field selection

### **Security Measures**
- **Rate Limiting** - Configurable limits per endpoint
- **Input Sanitization** - XSS and injection prevention
- **Session Security** - Secure cookie configuration
- **CORS Policy** - Restricted cross-origin requests

### **Scalability Features**
- **Modular Architecture** - Easy to extend and maintain
- **Error Handling** - Comprehensive error management
- **Logging System** - Request/error logging for monitoring
- **Environment Configuration** - Multi-environment deployment ready

---

## 🎯 **API Endpoints**

### **Authentication**
```
POST /register    - User registration
POST /login       - User authentication
GET  /logout      - User logout
```

### **Campgrounds**
```
GET    /campgrounds           - List all campgrounds
POST   /campgrounds           - Create new campground
GET    /campgrounds/:id       - Get specific campground
PUT    /campgrounds/:id       - Update campground
DELETE /campgrounds/:id       - Delete campground
```

### **Reviews**
```
POST   /campgrounds/:id/reviews           - Create review
DELETE /campgrounds/:id/reviews/:reviewId - Delete review
```

---

## 🧪 **Testing & Quality Assurance**

### **Validation Testing**
- **JOI Schema Validation** - Comprehensive input testing
- **Route Authorization** - Permission-based access testing
- **File Upload Validation** - Size, type, and security testing
- **Database Constraints** - Data integrity validation

### **Security Testing**
- **XSS Prevention** - Script injection testing
- **CSRF Protection** - Cross-site request forgery prevention
- **Rate Limiting** - Brute force attack prevention
- **Input Sanitization** - Malicious input filtering

---

## 🏆 **Technical Highlights**

### **Why This Project Stands Out:**

1. **🔒 Production-Ready Security** - Implements industry-standard security practices
2. **🏗️ Scalable Architecture** - Modular design with separation of concerns
3. **📊 Advanced Data Modeling** - Complex relationships with proper validation
4. **🗺️ Real-World Integrations** - Third-party API integrations (Cloudinary, MapBox)
5. **⚡ Performance Optimized** - Database indexing, pagination, and caching strategies
6. **🛡️ Robust Error Handling** - Comprehensive error management and user feedback
7. **📱 Responsive Design** - Mobile-first approach with modern UI/UX

---

## 🤝 **Contributing**

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### **Development Process**
```bash
# Fork the repository
# Create feature branch
git checkout -b feature/amazing-feature

# Commit changes
git commit -m 'Add amazing feature'

# Push to branch
git push origin feature/amazing-feature

# Open Pull Request
```

---

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

---

## 🙏 **Acknowledgments**

- **Colt Steele** - Original project concept and curriculum
- **Bootstrap Team** - UI framework
- **Passport.js Contributors** - Authentication framework
- **MongoDB Team** - Database platform
- **Cloudinary** - Image hosting and optimization

---

## 📈 **Project Stats**

![GitHub last commit](https://img.shields.io/github/last-commit/yourusername/campon)
![GitHub issues](https://img.shields.io/github/issues/yourusername/campon)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/campon)
![GitHub stars](https://img.shields.io/github/stars/yourusername/campon)

**⭐ Star this repository if you found it helpful!**

---

## 🎯 **Project Inspiration**

**CampOn was inspired by coding YelpCamp** - a project that taught me the fundamentals of full-stack web development, authentication systems, and modern web security practices. This implementation represents my evolution as a developer, incorporating advanced patterns, enterprise-grade security, and production-ready architecture.

---



[Portfolio](https://yourportfolio.com) • [LinkedIn](https://linkedin.com/in/yourprofile) • [Twitter](https://twitter.com/yourhandle)

</div>
