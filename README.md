# 🛒 MERN Stack E-Commerce Store

<div align="center">

![MERN](https://img.shields.io/badge/MERN-Stack-success?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green?style=for-the-badge\&logo=mongodb)
![Express](https://img.shields.io/badge/Express.js-Backend-black?style=for-the-badge\&logo=express)
![React](https://img.shields.io/badge/React-Frontend-blue?style=for-the-badge\&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Server-brightgreen?style=for-the-badge\&logo=node.js)

### 🚀 Modern Full Stack E-Commerce Platform

Build a scalable, responsive, and feature-rich online shopping experience using the MERN Stack.

</div>

---

# 📌 Project Overview

This project is a complete **MERN Stack E-Commerce Store** designed for modern online shopping experiences. The application provides users with secure authentication, product browsing, shopping cart functionality, payment integration, and an admin dashboard for store management.

The goal of this project is to create a production-ready online store with:

* Modern UI/UX
* Secure Authentication
* Product Management
* Payment Gateway Integration
* Order Tracking
* Admin Dashboard
* Responsive Design
* API-Based Architecture

---

# 🧱 Tech Stack

| Frontend      | Backend            | Database      | Authentication   | Payments      |
| ------------- | ------------------ | ------------- | ---------------- | ------------- |
| React.js      | Node.js            | MongoDB       | JWT/Auth         | Stripe/PayPal |
| Redux Toolkit | Express.js         | Mongoose      | bcrypt.js        | Razorpay      |
| Tailwind CSS  | REST API           | MongoDB Atlas | Cookies          |               |
| Axios         | Express Middleware |               | Protected Routes |               |

---

# 📂 Project Structure

```bash
mern-ecommerce-store/
│
├── client/                     # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── services/
│   │   ├── routes/
│   │   └── App.jsx
│
├── server/                     # Node Backend
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── server.js
│
├── .env
├── package.json
└── README.md
```

---

# 🎨 UI Modules & Screens

## 🏠 Home Page

### Features:

* Hero Banner
* Featured Products
* Categories Section
* Flash Sale Section
* Trending Products
* Customer Reviews
* Newsletter Subscription

```text
 --------------------------------------------------
| LOGO | Search Bar             | Cart | Profile |
 --------------------------------------------------
|              HERO BANNER                        |
 --------------------------------------------------
| Categories | Featured Products | Deals          |
 --------------------------------------------------
| Product Cards Grid                              |
 --------------------------------------------------
```

---

## 👤 Authentication Module

### Includes:

* User Registration
* Login System
* Forgot Password
* Reset Password
* JWT Authentication
* Role-Based Access

### Security Features:

* Password Hashing
* Protected Routes
* Token Validation
* Secure Cookies

---

## 🛍️ Product Module

### Features:

* Product Listing
* Product Details
* Product Search
* Product Filtering
* Sorting Options
* Product Reviews
* Product Ratings

### Filters:

* Category
* Price Range
* Rating
* Brand
* Availability

---

## 🛒 Shopping Cart Module

### Features:

* Add to Cart
* Remove from Cart
* Quantity Update
* Cart Persistence
* Price Calculation
* Coupon System

```text
 -----------------------------
| Product | Qty | Price      |
 -----------------------------
| Shoes   |  2  | $120       |
| Shirt   |  1  | $40        |
 -----------------------------
| Total        | $160        |
 -----------------------------
```

---

## 💳 Payment Module

### Payment Gateways:

* Stripe
* PayPal
* Razorpay

### Features:

* Secure Checkout
* Online Payments
* Order Confirmation
* Payment Validation
* Invoice Generation

---

## 📦 Order Management Module

### User Features:

* Order History
* Track Orders
* Download Invoice
* Cancel Orders

### Admin Features:

* Update Order Status
* Manage Deliveries
* View Orders

---

# 🛠️ Admin Dashboard

## Dashboard Features

### 👥 User Management

* View Users
* Delete Users
* Change Roles

### 📦 Product Management

* Add Products
* Edit Products
* Delete Products
* Upload Images

### 📈 Analytics

* Sales Statistics
* Revenue Charts
* Orders Count
* Top Selling Products

### 📬 Order Management

* Process Orders
* Shipping Status
* Payment Status

```text
 --------------------------------------
| Dashboard | Orders | Products | Users |
 --------------------------------------
| Total Sales: $12,000                 |
| Orders: 150                          |
| Users: 350                           |
 --------------------------------------
```

---

# 🔐 Authentication Flow

```mermaid
graph TD
A[User Register/Login] --> B[Server Validation]
B --> C[JWT Token Generated]
C --> D[Protected Routes Access]
D --> E[Authorized User]
```

---

# 🌐 API Endpoints

## 🔑 Authentication Routes

| Method | Endpoint           | Description   |
| ------ | ------------------ | ------------- |
| POST   | /api/auth/register | Register User |
| POST   | /api/auth/login    | Login User    |
| GET    | /api/auth/logout   | Logout User   |

---

## 📦 Product Routes

| Method | Endpoint          | Description        |
| ------ | ----------------- | ------------------ |
| GET    | /api/products     | Get All Products   |
| GET    | /api/products/:id | Get Single Product |
| POST   | /api/products     | Add Product        |
| PUT    | /api/products/:id | Update Product     |
| DELETE | /api/products/:id | Delete Product     |

---

## 🛒 Cart Routes

| Method | Endpoint             | Description |
| ------ | -------------------- | ----------- |
| POST   | /api/cart/add        | Add To Cart |
| GET    | /api/cart            | Get Cart    |
| DELETE | /api/cart/remove/:id | Remove Item |

---

# ⚡ Features Checklist

## Frontend

* [x] React Setup
* [x] Responsive UI
* [x] Redux Toolkit
* [x] Axios Integration
* [x] Protected Routes
* [ ] Dark Mode
* [ ] Wishlist
* [ ] Chat Support

---

## Backend

* [x] Express Server
* [x] MongoDB Connection
* [x] JWT Authentication
* [x] REST API
* [ ] Email Notifications
* [ ] Advanced Analytics

---

# 📱 Responsive Design

This project supports:

* 📱 Mobile Devices
* 💻 Laptops
* 🖥️ Desktop Screens
* 📲 Tablets

---

# 🚀 Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/mern-ecommerce-store.git
```

---

## 2️⃣ Navigate Into Project

```bash
cd mern-ecommerce-store
```

---

## 3️⃣ Install Frontend Dependencies

```bash
cd client
npm install
```

---

## 4️⃣ Install Backend Dependencies

```bash
cd ../server
npm install
```

---

## 5️⃣ Setup Environment Variables

Create a `.env` file inside server folder:

```env
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
STRIPE_SECRET=your_stripe_key
```

---

## 6️⃣ Run Backend

```bash
npm run server
```

---

## 7️⃣ Run Frontend

```bash
npm run dev
```

---

# 🔥 Future Enhancements

## Planned Features

* AI Product Recommendations
* Live Chat Support
* Voice Search
* Multi Vendor System
* Inventory Management
* PWA Support
* Mobile App Integration
* Real-Time Notifications

---

# 🧪 Testing

### Testing Tools:

* Jest
* Postman
* React Testing Library
* MongoDB Compass

---

# 📸 Preview Ideas

## Home Page

```text
+------------------------------------------------+
| HERO IMAGE                                     |
| BIG SALE TODAY                                 |
| SHOP NOW BUTTON                                |
+------------------------------------------------+
```

## Product Card

```text
+------------------+
| Product Image    |
| Product Name     |
| ⭐⭐⭐⭐⭐           |
| $120             |
| Add To Cart Btn  |
+------------------+
```

---

# 🌟 Learning Goals

This project helps in learning:

* Full Stack Development
* REST API Development
* Database Design
* Authentication Systems
* State Management
* Payment Integration
* Deployment Process
* Responsive Design

---

# ☁️ Deployment

## Frontend Deployment

* Vercel
* Netlify

## Backend Deployment

* Render
* Railway
* Cyclic

## Database Hosting

* MongoDB Atlas

---

# 👨‍💻 Developer Notes

### Recommended VS Code Extensions

* ES7 React Snippets
* Prettier
* Tailwind CSS IntelliSense
* MongoDB for VS Code
* Thunder Client

---

# 🤝 Contributing

Contributions are welcome.

### Steps:

1. Fork Repository
2. Create Feature Branch
3. Commit Changes
4. Push Changes
5. Open Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 💡 Inspiration

Inspired by modern e-commerce platforms like:

* Amazon
* Daraz
* Shopify
* eBay
* Alibaba

---

# 📬 Contact

### Developer: Your Name

📧 Email: [your-email@example.com](mailto:your-email@example.com)
🌐 Portfolio: your-portfolio-link
🐙 GitHub: your-github-link

---

<div align="center">

## ⭐ If you like this project, give it a star ⭐

### Made with ❤️ using MERN Stack

</div>
