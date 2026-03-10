# Customer Feedback Management System - Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Folder Structure](#folder-structure)
3. [Technologies Used](#technologies-used)
4. [Database Schema](#database-schema)
5. [Features](#features)
6. [API Endpoints](#api-endpoints)
7. [Frontend Components](#frontend-components)
8. [Authentication & Authorization](#authentication--authorization)
9. [Getting Started](#getting-started)

---

## 1. Project Overview

This is a **Customer Feedback Management System** built with a modern full-stack architecture. The application allows customers to submit feedback for products and administrators to manage feedback, products, categories, and users. The system features role-based access control (RBAC) with JWT authentication.

---

## 2. Folder Structure

```
Customer-Feedback-MS/
├── customer-feedback-backend/          # NestJS Backend API
│   ├── prisma/
│   │   ├── schema.prisma               # Database schema
│   │   ├── migrations/                  # Database migrations
│   │   ├── seed.ts                      # Database seeder
│   │   └── seeders.ts                   # Seeder utilities
│   ├── src/
│   │   ├── app.module.ts               # Main application module
│   │   ├── main.ts                     # Application entry point
│   │   ├── categories/                 # Categories module
│   │   │   ├── categories.controller.ts
│   │   │   ├── categories.service.ts
│   │   │   ├── categories.module.ts
│   │   │   └── dto/
│   │   ├── feedback/                   # Feedback module
│   │   │   ├── feedback.controller.ts
│   │   │   ├── feedback.service.ts
│   │   │   ├── feedback.module.ts
│   │   │   └── dto/
│   │   ├── products/                   # Products module
│   │   ├── notification/               # Notifications module
│   │   ├── response/                   # Response module (admin replies)
│   │   ├── user/                       # User management module
│   │   │   ├── user.controller.ts
│   │   │   ├── user.service.ts
│   │   │   ├── user.module.ts
│   │   │   ├── strategy/               # JWT strategy & guards
│   │   │   └── dto/
│   │   ├── prisma/                     # Prisma service
│   │   └── types/                       # TypeScript type definitions
│   ├── uploads/                         # File uploads directory
│   └── package.json
│
├── customer-feedback-frontend/         # React Frontend
│   ├── src/
│   │   ├── components/                 # Reusable components
│   │   │   ├── dashboard/              # Dashboard widgets
│   │   │   └── feedback/               # Feedback components
│   │   ├── layouts/                    # Layout components
│   │   │   ├── SideBarLayout.tsx       # Customer sidebar layout
│   │   │   └── AdminSidebarLayout.tsx  # Admin sidebar layout
│   │   ├── pages/
│   │   │   ├── auth/                   # Authentication pages
│   │   │   │   ├── Login.tsx
│   │   │   │   ├── Signup.tsx
│   │   │   │   └── ForgotPassword.tsx
│   │   │   ├── admin/                  # Admin pages
│   │   │   │   ├── dashboard/
│   │   │   │   ├── categories/
│   │   │   │   ├── products/
│   │   │   │   ├── users/
│   │   │   │   └── profile/
│   │   │   ├── user/                   # Customer pages
│   │   │   │   ├── dashboard/
│   │   │   │   ├── categories/
│   │   │   │   ├── feedback/
│   │   │   │   ├── contact/
│   │   │   │   └── profile/
│   │   │   └── shared/                 # Shared pages
│   │   │       └── AboutPage.tsx
│   │   ├── routes/
│   │   │   ├── AppRoutes.tsx           # Main routing configuration
│   │   │   └── ProtectedRoute.tsx       # Route protection
│   │   ├── services/                   # API service layer
│   │   │   ├── api.tsx                 # Axios instance with interceptors
│   │   │   ├── authService.tsx
│   │   │   ├── feedbackService.ts
│   │   │   ├── productService.ts
│   │   │   ├── categoryService.ts
│   │   │   ├── userService.ts
│   │   │   └── adminService.tsx
│   │   ├── types/                      # TypeScript type definitions
│   │   │   ├── user.ts
│   │   │   ├── product.ts
│   │   │   ├── feedback.ts
│   │   │   └── category.ts
│   │   └── styles/                     # CSS files
│   └── package.json
│
└── DOCUMENTATION.md                    # This file
```

---

## 3. Technologies Used

### Backend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **NestJS** | ^11.0.1 | Progressive Node.js framework |
| **Prisma** | ^7.4.0 | Database ORM |
| **PostgreSQL** | - | Primary database |
| **JWT (@nestjs/jwt)** | ^11.0.2 | Token-based authentication |
| **Passport** | ^0.7.0 | Authentication middleware |
| **bcryptjs** | ^3.0.3 | Password hashing |
| **class-validator** | ^0.14.3 | DTO validation |
| **date-fns** | ^4.1.0 | Date manipulation |
| **slugify** | ^1.6.6 | URL-friendly slugs |
| **multer** | ^2.0.2 | File uploads |
| **uuid** | ^13.0.0 | Unique ID generation |

### Frontend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | ^19.2.0 | UI library |
| **Vite** | ^7.3.1 | Build tool |
| **TypeScript** | ~5.9.3 | Type safety |
| **React Router** | ^7.13.0 | Client-side routing |
| **Axios** | ^1.13.6 | HTTP client |
| **Tailwind CSS** | ^3.4.19 | Utility-first CSS |
| **Lucide React** | ^0.575.0 | Icon library |

### Why These Technologies?

1. **NestJS**: Provides a structured, modular architecture similar to Angular but for Node.js. Excellent for building scalable enterprise applications.

2. **Prisma**: Type-safe database access with automatic migrations. Developer experience is excellent with auto-generated type definitions.

3. **PostgreSQL**: Robust, ACID-compliant relational database ideal for structured data like feedback and user records.

4. **JWT**: Stateless authentication perfect for REST APIs. Allows for easy token refresh and revocation.

5. **React + Vite**: Fast development experience with hot module replacement. Vite provides lightning-fast builds.

6. **Tailwind CSS**: Rapid UI development with utility classes. Easy to maintain and customize.

7. **TypeScript**: Catches type errors at compile time, improving code quality and developer productivity.

---

## 4. Database Schema

### Entity Relationship Diagram

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│    User     │       │  Category   │       │   Product   │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (UUID)   │       │ id (UUID)   │       │ id (UUID)   │
│ name        │       │ name        │       │ name        │
│ email       │       │ slug        │       │ description │
│ password    │       │ description │       │ img         │
│ role        │       │ parentId    │       │ categoryId  │
│ createdAt   │       │ isActive    │       │ createdAt   │
│ updatedAt   │       │ sortOrder   │       │ updatedAt   │
└──────┬──────┘       └──────┬──────┘       └──────┬──────┘
       │                    │                    │
       │                    │                    │
       ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────┐
│                      Feedback                            │
├─────────────────────────────────────────────────────────┤
│ id (UUID)                                                │
│ productId (FK)                                          │
│ userId (FK)                                             │
│ rating (1-5)                                            │
│ review                                                  │
│ createdAt                                               │
│ updatedAt                                               │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                      Response                            │
├─────────────────────────────────────────────────────────┤
│ id (UUID)                                                │
│ feedbackId (FK)                                         │
│ adminId (FK)                                            │
│ message                                                 │
│ createdAt                                               │
│ updatedAt                                               │
└─────────────────────────────────────────────────────────┘

┌─────────────────┐       ┌─────────────────┐
│  Notification  │       │  RefreshToken   │
├─────────────────┤       ├─────────────────┤
│ id (UUID)      │       │ id (UUID)       │
│ userId (FK)    │       │ token           │
│ title          │       │ userId (FK)     │
│ message        │       │ expiresAt       │
│ isRead         │       │ createdAt       │
│ createdAt      │       └─────────────────┘
└─────────────────┘

┌─────────────────┐
│  RevokedToken   │
├─────────────────┤
│ id (UUID)      │
│ token          │
│ reason         │
│ revokedAt      │
└─────────────────┘
```

### Model Descriptions

| Model | Description |
|-------|-------------|
| **User** | Stores user information with roles (CUSTOMER, ADMIN). Includes password hashing. |
| **Category** | Hierarchical categories with parent-child relationships. Supports slug generation. |
| **Product** | Products linked to categories. Stores product images and descriptions. |
| **Feedback** | Customer reviews with ratings (1-5). Unique constraint per user-product pair. |
| **Response** | Admin responses to customer feedback. |
| **Notification** | User notifications for feedback updates. |
| **RefreshToken** | JWT refresh tokens for session management. |
| **RevokedToken** | Blacklisted tokens for logout functionality. |

---

## 5. Features

### Customer Features
- User registration and login
- Browse product categories
- View products within categories
- Submit feedback/ratings for products
- View own feedback history
- Dashboard with feedback statistics
- Contact form
- Profile management

### Admin Features
- Admin dashboard with analytics
- Category management (CRUD)
- Product management (CRUD)
- User management (CRUD)
- View all feedback
- Respond to customer feedback
- Notification management

### Authentication & Security
- JWT-based authentication
- Access token + refresh token mechanism
- Token revocation on logout
- Password hashing with bcrypt
- Role-based route protection
- Protected API endpoints

---

## 6. API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /user/register | Register new user |
| POST | /user/login | User login |
| POST | /user/logout | User logout |
| POST | /user/refresh | Refresh access token |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /user | Get all users |
| GET | /user/me | Get current user |
| GET | /user/:id | Get user by ID |
| PATCH | /user/:id | Update user |
| DELETE | /user/:id | Delete user |

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /products | Get all products |
| GET | /products/:id | Get product by ID |
| POST | /products | Create product |
| PATCH | /products/:id | Update product |
| DELETE | /products/:id | Delete product |

### Categories
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /categories | Get all categories |
| GET | /categories/:id | Get category by ID |
| POST | /categories | Create category |
| PATCH | /categories/:id | Update category |
| DELETE | /categories/:id | Delete category |

### Feedback
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /feedback | Get all feedback |
| GET | /feedback/:id | Get feedback by ID |
| POST | /feedback | Create feedback |
| PATCH | /feedback/:id | Update feedback |
| DELETE | /feedback/:id | Delete feedback |
| GET | /feedback/product/:productId | Get feedback by product |

### Responses
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /response | Create response to feedback |

### Notifications
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /notification | Get user notifications |
| PATCH | /notification/:id | Mark as read |

---

## 7. Frontend Components

### Layouts
- **SidebarLayout**: Main layout for customer users with navigation
- **AdminSidebarLayout**: Layout for admin users with admin navigation

### Pages (Customer)
- **Login**: Authentication page
- **UserDashboard**: Customer dashboard with stats
- **UserCategoryPage**: Browse categories and products
- **UserFeedbackPage**: Submit and view feedback
- **UserProfile**: User profile management
- **UserContact**: Contact form

### Pages (Admin)
- **AdminDashboard**: Admin analytics and overview
- **AdminCategoryPage**: Category management
- **AdminProductPage**: Product management with feedback view
- **AdminUserPage**: User management
- **AdminProfile**: Admin profile

### Reusable Components
- **AddFeedbackForm**: Form for submitting feedback
- **FeedbackList**: List of feedback items
- **RatingBreakdown**: Rating distribution display
- **RatingSummary**: Average rating display
- **RecentFeedback**: Recent feedback widget
- **UserFeedbackStats**: Statistics widget

---

## 8. Authentication & Authorization

### JWT Flow
1. User logs in with email/password
2. Server validates credentials and generates:
   - Access token (short-lived, 15 min default)
   - Refresh token (long-lived, 7 days)
3. Client stores tokens in localStorage
4. Access token is sent in Authorization header
5. On token expiration, client uses refresh token to get new access token
6. On logout, tokens are revoked/blacklisted

### Role-Based Access
- **CUSTOMER**: Can browse, submit feedback, view own profile
- **ADMIN**: Full access to all features including user/product/category management

### Guards
- **RolesGuard**: Checks user role against allowed roles
- **JwtAuthGuard**: Validates JWT token
- **RevokedJwtGuard**: Checks if token is blacklisted

---

## 9. Getting Started

### Prerequisites
- Node.js (v18+)
- PostgreSQL (v14+)
- npm or yarn

### Backend Setup

```bash
# Navigate to backend
cd customer-feedback-backend

# Install dependencies
npm install

# Set up environment variables
# Create .env file with:
# DATABASE_URL="postgresql://user:password@localhost:5432/feedback_db"
# JWT_SECRET="your-jwt-secret"
# JWT_EXPIRES_IN="15m"
# JWT_REFRESH_SECRET="your-refresh-secret"
# JWT_REFRESH_EXPIRES_IN="7d"

# Run database migrations
npx prisma migrate dev

# Start development server
npm run start:dev
```

### Frontend Setup

```bash
# Navigate to frontend
cd customer-feedback-frontend

# Install dependencies
npm install

# Set up environment variables
# Create .env file with:
# VITE_API_URL="http://localhost:3000"

# Start development server
npm run dev
```

### Default Admin Account
After seeding the database:
- Email: admin@example.com
- Password: admin123

---

## 10. Project Architecture

### Backend Architecture (Clean Architecture)
```
src/
├── modules/           # Feature modules
│   ├── user/
│   ├── products/
│   ├── feedback/
│   ├── categories/
│   ├── notification/
│   └── response/
├── prisma/            # Database service
├── types/             # Custom TypeScript types
└── main.ts            # Entry point
```

### Frontend Architecture
```
src/
├── components/        # Reusable UI components
├── pages/             # Page components (route destinations)
├── services/         # API service layer
├── routes/           # Routing configuration
├── types/            # TypeScript interfaces
├── layouts/          # Layout wrappers
└── styles/           # Global styles
```

---

## 11. Security Considerations

1. **Password Security**: Passwords are hashed using bcrypt with salt rounds of 10
2. **Token Security**: JWT tokens are signed with strong secrets
3. **Token Revocation**: Logged out tokens are added to a blacklist
4. **Input Validation**: All DTOs use class-validator for request validation
5. **CORS**: Configure CORS appropriately for production
6. **Rate Limiting**: Consider adding rate limiting for production
7. **HTTPS**: Always use HTTPS in production

---

## 12. Scripts Reference

### Backend
```bash
npm run build          # Build the application
npm run start          # Start production server
npm run start:dev      # Start development with watch mode
npm run lint           # Lint code
npm run test           # Run tests
```

### Frontend
```bash
npm run dev            # Start development server
npm run build          # Build for production
npm run lint           # Lint code
npm run preview        # Preview production build
```

---

## 13. Future Enhancements

- Email notifications
- File/image upload for feedback
- Analytics dashboard with charts
- Social media authentication
- Two-factor authentication
- Real-time notifications using WebSockets
- Multi-language support
- Mobile responsive improvements

---

*Documentation generated for Customer Feedback Management System*

