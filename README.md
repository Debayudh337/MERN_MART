# MERN-MART

A production-ready, full-stack E-Commerce platform built using the MERN stack (MongoDB, Express.js, React.js, and Node.js). This platform features complete user authentication, a modular backend design, automated data seeding, product pagination, automated email notifications, and an integrated payment processing system via Razorpay.

## 🚀 Features

- **Full-Stack MERN Architecture:** Seamless interaction between a decoupled React frontend and an Express/Node.js REST API.
- **Robust Authentication:** Secure authentication using JSON Web Tokens (JWT) stored securely.
- **Payment Gateway Integration:** Secure and seamless checkout experience powered by Razorpay.
- **Automated Data Seeding:** Built-in seeder script to populate sample products and user data into the database quickly.
- **Product Pagination & Filtering:** Optimized endpoints for clean frontend product discovery without overloading data transfer.
- **Email Server Integration:** Automated system emails (e.g., order confirmations, credentials verification, or password resets).
- **File Upload Management:** Local storage handlers to handle dynamic product images and assets cleanly.

---

## 📂 Project Structure

As illustrated in the workspace, the repository separates concerns cleanly across dedicated layers:

```text
MERN-eCommerce/
├── backend/
│   ├── config/          # Database configuration and environment setups
│   ├── controllers/     # Route controller logic (Users, Products, Orders)
│   ├── data/            # Mock/Initial seed data profiles
│   ├── middleware/      # Custom error handling, JWT validation, and route guards
│   ├── models/          # Mongoose database schemas (User, Product, Order)
│   ├── routes/          # Express API route declarations
│   ├── utils/           # Utility functions (token generators, email dispatchers)
│   ├── seeder.js        # Script to seed database with sample data
│   └── server.js        # Server entry point
├── frontend/            # React client application
├── uploads/             # Locally stored dynamic product images/assets
└── .env       # Template for required environment variables
```

## 🛠️ Tech Stack

This platform is built using a robust, decoupled modern stack engineered for scalability, secure state management, and seamless third-party integrations.

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | React.js • Context API / Redux • Tailwind CSS / CSS Modules • Axios |
| **Backend** | Node.js • Express.js |
| **Database** | MongoDB • Mongoose ODM |
| **Security & Utilities** | JSON Web Tokens (JWT) • Bcrypt.js |
| **Integrations** | Razorpay SDK (Payments) • Nodemailer (Email Server) |

---

### 💻 Frontend Breakdown
- **Core Framework:** React.js for building a dynamic, component-driven user interface.
- **State Management:** Context API / Redux to handle global application state (e.g., cart items, user authentication status).
- **Styling:** Tailwind CSS and CSS Modules for responsive, rapid, and scoped styling layouts.
- **Data Fetching:** Axios for handling asynchronous HTTP requests to the backend API.

### ⚙️ Backend & Database
- **Runtime & Server:** Node.js combined with Express.js to structure a clean, modular RESTful API gateway.
- **Data Persistence:** MongoDB chosen for its flexible, document-based NoSQL storage capabilities.
- **Data Modeling:** Mongoose ODM utilized for schema validation, data relationships, and typecasting.

### 🔒 Security & Services
- **Authentication:** Dual-layered protection via secure JSON Web Tokens (JWT) for session management and route protection.
- **Cryptography:** Bcrypt.js used to securely salt and hash user passwords before database storage.
- **Payment Processing:** Integrated Razorpay SDK to handle secure, seamless end-to-end user checkouts.
- **Notifications:** Nodemailer setup for system-triggered transactional emails (e.g., registrations, receipts).
