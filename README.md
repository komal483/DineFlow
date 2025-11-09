# Restaurant Management System

## Introduction

Welcome to this comprehensive Restaurant Management System project! As if I'm presenting this to my teacher, let me explain everything about this application - what it is, why it exists, how it works, and every detail that makes it function. This is a full-stack web application designed to manage all aspects of a restaurant's operations, from customer bookings to kitchen management and billing.

## What is This Project?

This is a complete restaurant management solution built as a web application. It allows restaurants to digitize their operations, manage staff, handle customer reservations, maintain menus, process orders, and generate bills. The system supports multiple user roles with different permissions, ensuring that each staff member can only access what they need for their job.

## Why Does This Project Exist?

Traditional restaurant management often relies on paper-based systems, manual record-keeping, and verbal communications, which can lead to:
- Lost reservations
- Inventory mismanagement
- Billing errors
- Poor communication between staff
- Inefficient operations

This system solves these problems by providing a centralized, digital platform where all restaurant data is stored, managed, and accessed in real-time. It improves efficiency, reduces errors, and enhances the overall customer experience.

## Technology Stack and Why These Choices

### Backend Technologies
- **Node.js**: Chosen for its non-blocking I/O model, making it perfect for handling multiple concurrent restaurant operations like simultaneous bookings or order processing.
- **Express.js**: A minimal web framework for Node.js that provides robust routing and middleware capabilities.
- **MongoDB Atlas**: A cloud-based NoSQL database chosen for its flexibility in handling varied restaurant data structures and scalability for growing restaurant chains.

### Frontend Technologies
- **EJS (Embedded JavaScript)**: Server-side templating that allows dynamic content generation for different user roles and data display.
- **Bootstrap 4**: Responsive CSS framework ensuring the application works on all devices - crucial for staff using tablets or mobile devices.
- **jQuery**: JavaScript library for enhanced user interactions and AJAX calls for real-time updates.

### Security & Authentication
- **Passport.js**: Industry-standard authentication middleware for secure user login and session management.
- **bcrypt-nodejs**: Password hashing library to securely store user credentials.

### Additional Libraries
- **Multer**: Handles file uploads for images (menu items, staff photos, etc.)
- **Connect-flash**: Provides temporary messages for user feedback
- **Express-session**: Manages user sessions across requests
- **Moment.js**: Date and time handling for bookings and scheduling

## System Architecture: MVC Pattern

The application follows the Model-View-Controller (MVC) architectural pattern, which separates concerns for better maintainability:

### Model Layer (Data & Business Logic)
Located in `/models/` directory:
- **User.js**: Defines user schema with roles and authentication methods
- **Food.js, Drink.js**: Menu item structures
- **Table.js**: Table management with capacity and type
- **Booking.js**: Reservation system
- **Bill.js**: Invoice and payment tracking
- **Chef.js, Waiter.js, Customer.js**: Staff and customer data

### View Layer (User Interface)
Located in `/views/` directory:
- **EJS templates** render dynamic content
- **Base templates** (`/views/base/`): Common layouts (header, footer, navbar)
- **Module-specific views**: Separate interfaces for each feature (user management, bookings, etc.)
- **Role-based rendering**: Different views for admin, chef, waiter, customer

### Controller Layer (Request Handling)
Located in `/controllers/` directory:
- **user.controller.js**: Handles authentication, registration, profile management
- **table.controller.js**: Table CRUD operations and availability
- **booking.controller.js**: Reservation management
- **food.controller.js, drink.controller.js**: Menu management
- **bill.controller.js**: Invoice generation and payment processing
- **dashboard.controller.js**: Analytics and overview data

### Routes Layer (URL Mapping)
Located in `/routes/` directory:
- Maps URLs to controller functions
- Groups related functionality (e.g., `/users/*` for user operations)
- Applies middleware for authentication and authorization

## Database Schema and Data Relationships

The system uses MongoDB with the following key collections:

### User Collection
```javascript
{
  _id: ObjectId,
  Fname: String,
  LName: String,
  Contact: String,
  email: String,
  password: String (hashed),
  avatar: String,
  role: String (adminstrator, chef, waiter, customer, etc.),
  created_at: Date
}
```

### Table Collection
```javascript
{
  _id: ObjectId,
  Name: String,
  NumberPlace: Number,
  Type: String (family, lovers, alone),
  Description: String,
  created_at: Date
}
```

### Food/Drink Collections
```javascript
{
  _id: ObjectId,
  Name: String,
  Price: Number,
  Type: String,
  Category: String,
  Description: String,
  created_at: Date
}
```

### Booking Collection
```javascript
{
  _id: ObjectId,
  Date: String,
  time: String,
  number_place: Number,
  CustomerID: ObjectId (references Customer),
  created_at: Date
}
```

### Bill Collection
```javascript
{
  _id: ObjectId,
  Sub_Total: Number,
  Vat: Number,
  Total: Number,
  drink_id: ObjectId,
  food_id: ObjectId,
  waiter_id: ObjectId,
  table_id: ObjectId,
  CustomerID: ObjectId,
  created_at: Date
}
```

## Key Features and How Each Module Works

### 1. User Management System
**Purpose**: Manages all user accounts with role-based access control.

**How it works**:
- Users register with personal details and role selection
- Passwords are hashed using bcrypt before storage
- Passport.js handles authentication and session management
- Role methods (isAdmin(), isChef(), etc.) control access permissions

**Why it exists**: Ensures only authorized personnel access sensitive restaurant data.

### 2. Table Management
**Purpose**: Tracks table availability, capacity, and types.

**How it works**:
- Tables are categorized by size (2-person, 4-person, family)
- Real-time availability checking for bookings
- CRUD operations for adding/removing tables

**Why it exists**: Prevents overbooking and optimizes seating arrangements.

### 3. Menu Management (Food & Drink)
**Purpose**: Maintains the restaurant's menu with pricing and descriptions.

**How it works**:
- Separate collections for food and beverages
- Items categorized by type (appetizers, mains, desserts, alcoholic/non-alcoholic)
- Price updates reflect in billing calculations

**Why it exists**: Keeps menu information current and accurate for ordering and billing.

### 4. Booking System
**Purpose**: Handles customer reservations and table assignments.

**How it works**:
- Customers can book tables for specific dates and times
- System checks table availability before confirming
- Bookings link customers to specific tables

**Why it exists**: Manages customer expectations and prevents no-shows.

### 5. Billing System
**Purpose**: Generates invoices and tracks payments.

**How it works**:
- Bills combine food, drink, and service charges
- VAT calculation for tax compliance
- Links to specific orders, waiters, and tables for accountability

**Why it exists**: Ensures accurate financial tracking and customer billing.

### 6. Staff Management (Chefs, Waiters)
**Purpose**: Manages restaurant personnel information.

**How it works**:
- Detailed profiles including salary, experience, contact info
- Role-specific access to relevant system features

**Why it exists**: Maintains staff records and enables role-based system access.

## How the System Works: Complete Workflow

1. **Customer Journey**:
   - Customer registers/logs in
   - Browses available tables and makes booking
   - Views menu and places order (through waiter)
   - Receives bill and payment processing

2. **Staff Operations**:
   - **Admin**: Full system access, user management, system configuration
   - **Chef**: Menu management, kitchen operations
   - **Waiter**: Table service, order taking, customer interaction
   - **Customer**: Booking and menu viewing

3. **Order Flow**:
   - Customer books table → Waiter takes order → Chef prepares food → Bill generated → Payment processed

## Installation and Setup

### Prerequisites
- Node.js installed
- MongoDB Atlas account (or local MongoDB)
- Git

### Step-by-Step Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd restaurant
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment Configuration**:
   - Create `.env` file in root directory
   - Add MongoDB Atlas connection string:
   ```
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/restaurant
   ```

4. **Database Setup**:
   ```bash
   node seeder/seeder.js
   ```
   This populates the database with sample data for testing.

5. **Start the Application**:
   ```bash
   npm start
   ```
   Or for development:
   ```bash
   npm run dev
   ```

6. **Access the Application**:
   - Open browser to `http://localhost:3000`
   - Login with default credentials

## Usage Guide

### Default Login Credentials
- **Admin**: adminstrator@gmail.com / password
- **Chef**: chef@gmail.com / password
- **Waiter**: waiter@gmail.com / password
- **Customer**: customer@gmail.com / password

### Navigation and Features

1. **Dashboard**: Overview of restaurant operations, statistics, recent activity
2. **User Management**: Add/edit staff and customer accounts
3. **Table Management**: Configure dining areas and seating
4. **Menu Management**: Update food and drink offerings
5. **Booking System**: Handle reservations and table assignments
6. **Billing**: Generate and manage invoices

## Security Features

### Authentication & Authorization
- **Passport.js Local Strategy**: Secure username/password authentication
- **bcrypt Password Hashing**: Protects user credentials with salt rounds
- **Session Management**: Secure session handling with configurable timeouts
- **Role-Based Access Control**: Users can only access features relevant to their role

### Data Protection
- **Input Validation**: Express-validator prevents malicious input
- **SQL Injection Prevention**: MongoDB parameterized queries
- **XSS Protection**: EJS automatic escaping prevents cross-site scripting

## File Structure Explanation

```
restaurant/
├── app.js                 # Main application entry point
├── package.json           # Dependencies and scripts
├── config/
│   ├── database.js        # MongoDB connection setup
│   └── passport-setup.js  # Authentication configuration
├── models/                # Data models (User, Food, etc.)
├── controllers/           # Business logic handlers
├── routes/                # URL routing definitions
├── views/                 # EJS templates
│   ├── base/             # Common layout components
│   ├── user/             # User management views
│   ├── table/            # Table management views
│   └── ...               # Other feature views
├── public/                # Static assets (CSS, JS, images)
├── uploads/               # User-uploaded files
└── seeder/               # Database seeding scripts
```

## Why Each File/Directory Exists

- **app.js**: The heart of the application - sets up Express server, middleware, routes
- **config/**: Configuration files keep sensitive data separate from code
- **models/**: Define data structures and validation rules
- **controllers/**: Contain the logic for processing requests and responses
- **routes/**: Map URLs to controller functions, organize API endpoints
- **views/**: Present data to users in a structured, role-appropriate way
- **public/**: Static files that don't change (stylesheets, client-side scripts)
- **uploads/**: Dynamic user-generated content (profile pictures, menu images)
- **seeder/**: Provides initial data for development and testing

## Development Best Practices Implemented

1. **Modular Architecture**: Separated concerns make the code maintainable
2. **Error Handling**: Try-catch blocks and error middleware
3. **Input Validation**: Prevents invalid data entry
4. **Security Measures**: Authentication, authorization, data sanitization
5. **Code Organization**: Consistent file structure and naming conventions
6. **Documentation**: Comments explain complex logic
7. **Version Control**: Git tracking of changes

## Challenges and Solutions

### Challenge: Managing Multiple User Roles
**Solution**: Implemented role-based access control with methods like `isAdmin()`, `isChef()` in the User model.

### Challenge: Real-time Data Updates
**Solution**: Used AJAX calls and session management for dynamic content updates.

### Challenge: Complex Data Relationships
**Solution**: MongoDB's flexible schema handles relationships between bookings, bills, and customers.

### Challenge: Security
**Solution**: Multiple layers of security including hashing, validation, and access control.

## Future Enhancements

The system could be extended with:
- Real-time notifications for kitchen orders
- Mobile app for waiters
- Online payment integration
- Customer loyalty programs
- Inventory management
- Analytics dashboard with charts

## Conclusion

This Restaurant Management System demonstrates a complete understanding of full-stack web development principles. It combines modern technologies with practical business needs, implementing security best practices and scalable architecture. The MVC pattern ensures maintainable code, while the role-based system provides appropriate access control. From database design to user interface, every component serves a specific purpose in creating an efficient restaurant management solution.

The project showcases skills in:
- Backend development with Node.js and Express
- Database design and management with MongoDB
- Frontend development with EJS and Bootstrap
- Security implementation
- System architecture and design patterns
- User experience and interface design

This is not just a technical project, but a practical solution that could be implemented in real restaurants to improve operations and customer service.
