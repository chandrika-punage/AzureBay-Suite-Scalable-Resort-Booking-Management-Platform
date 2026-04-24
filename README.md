# 🏖️ Beach Resort | Hotel Room Booking System

A comprehensive full-stack **Hotel Room Booking and Management System** built with modern web technologies. This application provides a complete solution for hotel room reservations, user management, and administrative operations.

---

## ✨ Features

### 🔐 Authentication & Authorization
- User Registration & Login with Email Verification
- JWT Authentication (Access Token + Refresh Token)
- Password Reset Functionality
- Role-based Access Control (Admin / User)
- Account Status Management (Active / Blocked / Verified)

### 🏠 Room Management
- Add, Edit, Delete Rooms
- Room Image Upload
- Room Categories:
  - Single Room
  - Couple Room
  - Family Room
  - Presidential Room
- Room Status:
  - Available
  - Unavailable
  - Booked
- Featured Rooms
- Search & Filter Rooms
- Capacity & Pricing Management

### 📅 Booking System
- Date-based Booking
- Booking Validation
- Booking Status:
  - Pending
  - Approved
  - Cancelled
  - Completed
- Booking History for Users
- Admin Booking Management
- Automatic Room Status Updates

### ⭐ Review System
- 1 to 5 Star Ratings
- Add Reviews
- Edit/Delete Reviews
- Average Rating Calculation

### 👤 User Management
- Profile Management
- Avatar Upload
- Role Management
- Block / Unblock Users
- Admin User Controls

### 📊 Admin Dashboard
- Total Users
- Total Rooms
- Total Bookings
- Real-time Statistics
- Charts & Analytics
- Room Inventory Management

---

## 🛠️ Technology Stack

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- Bcrypt.js
- Multer
- SendGrid
- Winston
- Morgan
- Helmet
- CORS
- Express Rate Limit

### Frontend (Client)
- Next.js 13
- React 18
- Redux Toolkit
- Ant Design
- Styled Components
- Axios
- Day.js
- React Icons

### Admin Panel
- React 18
- Redux Toolkit
- Ant Design
- Tailwind CSS
- React Router DOM
- React CountUp
- JWT Decode

---

## 🏗️ System Architecture

```text
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Admin Panel   │    │    Backend      │
│   (Next.js)     │    │   (React.js)    │    │   (Node.js)     │
│                 │    │                 │    │                 │
│ • User Interface│    │ • Dashboard     │    │ • REST API      │
│ • Room Booking  │◄──►│ • Management    │◄──►│ • Authentication│
│ • User Profile  │    │ • Analytics     │    │ • Business Logic│
│ • Reviews       │    │ • CRUD Ops      │    │ • File Upload   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                        │
                                                        ▼
                                               ┌─────────────────┐
                                               │    MongoDB      │
                                               │                 │
                                               │ • Users         │
                                               │ • Rooms         │
                                               │ • Bookings      │
                                               │ • Reviews       │
                                               └─────────────────┘

🚀 Usage
For Users
Register / Login
Browse Available Rooms
Search & Filter Rooms
Book Rooms
Manage Bookings
Cancel Reservations
Leave Reviews
Update Profile
For Admins
Dashboard Statistics
Manage Users
Manage Rooms
Manage Bookings
Moderate Reviews
Monitor Activity
🔒 Security Features
JWT Authentication
Access & Refresh Tokens
Password Hashing
Input Validation
Rate Limiting
Secure CORS Setup
Helmet Security Headers
File Upload Restrictions
Environment Variables Protection
📱 Responsive Design

Optimized for:

💻 Desktop
📱 Mobile
📟 Tablet
🌐 All Screen Sizes
📌 Project Highlights
Full Stack MERN Architecture
Separate Admin Panel
Secure Authentication
Real-time Dashboard
Booking Workflow
Clean UI / UX
Production Ready Structure
👨‍💻 Author

Chandrika Punage

⭐ Support

If you like this project, give it a Star ⭐ on GitHub.
