# EliteCart

A modern full-stack e-commerce application built with **Flutter**, **Node.js**, **Express**, and **MongoDB**. EliteCart demonstrates modern mobile application development practices including secure authentication, RESTful APIs, state management, payment integration, cloud storage, and scalable backend architecture.

---

# Features

EliteCart is a feature-rich e-commerce solution designed for learning, rapid prototyping, and real-world deployment.

## Frontend (Flutter)

### User Authentication

* Google Sign-In integration
* Firebase Authentication
* Secure token storage using `flutter_secure_storage`
* Persistent login using `GetStorage` and `SharedPreferences`

### Product Catalog

* Browse products by categories and brands
* Featured banners and promotional sliders
* Product detail pages
* Ratings and reviews
* Expandable product descriptions

### Cart & Wishlist

* Add and remove products from cart
* Wishlist management
* Update product quantity
* Remove items from cart

### Order Management

* Place orders
* View order history
* Track order status

### UI & UX

* Modern responsive design
* Carousel sliders
* Smooth page indicators
* Custom fonts
* Iconsax icons
* Local asset management

### API Integration

* REST API communication using HTTP
* Cookie management using CookieJar
* Environment configuration using Flutter Dotenv

### Analytics

* Firebase Analytics integration

### Utilities

* Image Picker
* URL Launcher

---

## Backend (Node.js / Express)

### Authentication

* JWT Authentication
* Google Authentication
* User Registration & Login
* Authentication Middleware

### Product Management

* CRUD operations for Products
* Categories Management
* Brands Management
* Cloudinary Image Upload

### Shopping Features

* Shopping Cart
* Wishlist
* Order Management

### Reviews

* Add Reviews
* Edit Reviews
* Product Ratings

### Payment

* Razorpay Integration
* HMAC SHA-256 Signature Verification
* Secure Payment Verification

### Email Service

* HTML Order Confirmation Emails
* Nodemailer Integration

### Performance

* Redis Cache-Aside Strategy
* Cache Invalidation
* Optimized MongoDB Queries
* Indexed Mongoose Models

### Database

* MongoDB
* Mongoose ODM

---

# Tech Stack

## Frontend

* Flutter
* Dart
* GetX
* Firebase Authentication
* Firebase Analytics
* HTTP
* Flutter Secure Storage
* SharedPreferences
* GetStorage
* CookieJar
* Flutter Dotenv

## Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Redis
* JWT
* Razorpay
* Nodemailer
* Cloudinary

---

# Getting Started

## Prerequisites

* Flutter SDK >= 3.4.3 < 4.0.0
* Dart SDK
* Node.js
* MongoDB

---

# Installation

## Clone Repository

```bash
git clone https://github.com/the-fool07/Elite_Cart.git
cd Elite_Cart
```

---

## Frontend Setup

```bash
cd FE
flutter pub get
flutter run
```

---

## Backend Setup

```bash
cd src
npm install
```

Create a `.env` file inside the backend directory.

```env
PORT=8000

MONGODB_URL=mongodb://localhost:27017/your_database_name

# Redis
REDIS_URL=rediss://default:YOUR_PASSWORD@your-upstash-url.upstash.io:6379

# Razorpay
RAZORPAY_KEY_ID=rzp_test_YOUR_KEY
RAZORPAY_KEY_SECRET=YOUR_KEY_SECRET

# Nodemailer
SMTP_HOST=smtp.gmail.com
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
```

Start the backend server.

```bash
npm run start
```

---

# Project Structure

```text
Elite_Cart
│
├── FE
│   ├── assets
│   ├── lib
│   ├── pubspec.yaml
│   └── ...
│
├── src
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── utils
│   ├── app.ts
│   └── ...
│
├── README.md
└── package.json
```

---

# Assets

The application includes organized asset folders:

* `assets/icons/brands/`
* `assets/images/`
* `assets/images/banner/`
* `assets/images/category/`
* `assets/images/product/`
* `assets/logos/`

Custom fonts:

* Poppins
* Coolvetica

---

# API Endpoints

| Module         | Endpoint             |
| -------------- | -------------------- |
| Authentication | `/api/v1/auth`       |
| Users          | `/api/v1/users`      |
| Products       | `/api/v1/products`   |
| Categories     | `/api/v1/categories` |
| Brands         | `/api/v1/brands`     |
| Cart           | `/api/v1/cart`       |
| Wishlist       | `/api/v1/wishlist`   |
| Orders         | `/api/v1/orders`     |
| Payments       | `/api/v1/payments`   |
| Reviews        | `/api/v1/reviews`    |
| Upload Utility | `/api/v1/utils`      |

Most endpoints are protected using JWT authentication middleware.

---

# Environment Variables

### Frontend

Create a `.env` file for frontend API URLs and configuration using `flutter_dotenv`.

### Backend

Required variables:

* `PORT`
* `MONGODB_URL`
* `REDIS_URL`
* `RAZORPAY_KEY_ID`
* `RAZORPAY_KEY_SECRET`
* `SMTP_HOST`
* `SMTP_USER`
* `SMTP_PASS`

---

# Contributing

Contributions are welcome.

If you'd like to improve the project, please open an issue first to discuss the proposed changes before submitting a pull request.

---

# Notes

* Configure API endpoints according to your deployment.
* Review security settings before deploying to production.
* This project is intended for educational purposes, portfolio demonstration, and full-stack application development practice.
