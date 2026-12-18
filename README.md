# KISHANSAATHI# 🌾 KishanSaathi – Agricultural Produce Pooling & Aggregation Platform

**Empowering Farmers Through Collective Produce Aggregation**

KishanSaathi is a full-stack, role-based agricultural platform designed to empower smallholder farmers by enabling collective produce aggregation (pooling) and connecting them directly with potential buyers.

The platform allows farmers to combine their harvests to meet bulk buyer requirements while providing buyers with an organized marketplace to discover available agricultural produce and place orders.

---

## 📌 Project Overview

KishanSaathi simplifies agricultural produce trading through a collaborative pooling system.

### 👥 Platform Modules

- **Farmers:** Create pools, contribute produce, track contributions, lock pools, and manage buyer orders.
- **Buyers:** Discover available produce pools, check stock, compare prices, and place orders.
- **System:** Provides secure authentication, role-based authorization, transaction management, and data validation.

---

## 🔑 Core Domain & Key Concepts

### Pool Status Lifecycle

The platform follows a structured pool lifecycle:

```text
          ┌──────────────────────┐
          │     OPEN (Collection)│
          │                      │
          │  • Create Pool       │
          │  • Join Pool         │
          │  • Add Contributions│
          │  • Track Target Qty  │
          └──────────┬───────────┘
                     │
              Owner Locks Pool
              or Target Reached
                     │
          ┌──────────▼───────────┐
          │   LOCKED (Selling)   │
          │                      │
          │  • Stock Available   │
          │  • Buyers Can Order  │
          │  • Farmers Manage    │
          │    Incoming Orders   │
          └──────────┬───────────┘
                     │
              Active Sales
                     │
              ┌──────┴──────┐
              │             │
       ┌──────▼─────┐ ┌─────▼─────┐
       │   SELLING  │ │   SOLD    │
       │            │ │           │
       │ Active     │ │ Pool      │
       │ Orders     │ │ Completed │
       └────────────┘ └───────────┘
```

### Information Visibility Rules

| Information | OPEN Phase | LOCKED / SELLING Phase |
|---|---|---|
| Target Quantity | Farmer | Hidden |
| Current Quantity | Farmer | Farmer |
| Remaining Quantity | Farmer | Hidden |
| Available Stock | Hidden | Buyer |
| Contributors | Farmer | Hidden |
| Price | Farmer | Buyer |

---

## ✨ Key Features

### 👨‍🌾 Farmer Module

- **Pool Creation & Management:** Create agricultural produce pools with target quantities, prices, and pickup locations.
- **Collaborative Pooling:** Allow multiple farmers to join open pools and contribute their produce.
- **Automatic Pool Locking:** Automatically lock pools when the target quantity is reached.
- **Manual Pool Locking:** Pool owners can manually lock pools to initiate the selling phase.
- **Order Management:** Review, accept, or reject incoming buyer orders.
- **Contribution Tracking:** Monitor farmer contributions, current quantity, and remaining target quantity.

### 🛒 Buyer Module

- **Marketplace Discovery:** Explore nearby locked and selling pools with available agricultural stock.
- **Advanced Filtering:** Search and filter pools based on crop, price, and location.
- **Order Placement:** Place orders against available stock with inventory verification.
- **Order Tracking:** Monitor order approval status.
- **Seller Contact Details:** View seller contact information after order confirmation.

### ⚙️ Backend & Security

- **Role-Based Access Control (RBAC):** JWT-based authentication with separate farmer and buyer authorization.
- **Secure Authentication:** Password hashing using bcrypt.
- **Transaction Management:** ACID-compliant MySQL transactions for safe order processing.
- **Inventory Protection:** Prevent overselling and race conditions during simultaneous order placement.
- **Input Validation:** Validate incoming requests and restrict request sizes.
- **Error Handling:** Consistent API error responses and appropriate HTTP status codes.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Routing | React Router |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Database Driver | mysql2 |
| Authentication | JWT |
| Password Security | bcrypt |
| Styling | Tailwind CSS |

---

## 📂 Project Structure

```text
KishanSaathi/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── poolController.js
│   │   └── orderController.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── models/
│   │   ├── userModel.js
│   │   ├── poolModel.js
│   │   └── orderModel.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── poolRoutes.js
│   │   └── orderRoutes.js
│   │
│   ├── package.json
│   └── server.js
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── PoolCard
    │   │   ├── BuyerPoolCard
    │   │   ├── Layout
    │   │   └── Section
    │   │
    │   ├── context/
    │   │   └── AuthContext
    │   │
    │   ├── pages/
    │   │   ├── auth/
    │   │   ├── buyer/
    │   │   └── farmer/
    │   │
    │   ├── routes/
    │   │   ├── AppRoutes
    │   │   └── ProtectedRoute
    │   │
    │   ├── services/
    │   │   ├── api.js
    │   │   ├── authService
    │   │   └── validation
    │   │
    │   ├── App.jsx
    │   ├── main.jsx
    │   └── index.css
    │
    └── package.json
```

---

## 🚀 Getting Started & Local Setup

Follow these instructions to run KishanSaathi on your local machine.

### 1. Prerequisites

Make sure you have installed:

- Node.js (v18 or above recommended)
- npm
- MySQL Server (v8.0 or above)
- Git

### 2. Clone the Repository

```bash
git clone https://github.com/saurabhcse75/KishanSaathi_Project.git

cd KishanSaathi_Project
```

### 3. Database Configuration

Create a MySQL database named:

```sql
CREATE DATABASE kishansaathi;
```

Configure your backend `.env` file:

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=kishansaathi
JWT_SECRET=your_jwt_secret_key
```

### 4. Backend Setup

Open a terminal and execute:

```bash
cd backend
npm install
npm start
```

The backend server will run on:

```text
http://localhost:5000
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend application will run on:

```text
http://localhost:5173
```

### 6. Verify the Application

1. Open the frontend application in your browser.
2. Register a new Farmer account.
3. Create an agricultural produce pool.
4. Register a separate Buyer account.
5. Discover the pool after it gets locked.
6. Place an order and verify the order management workflow.

---

## 🔐 Security & Reliability

- JWT-based authentication.
- Role-based access control.
- Secure password hashing with bcrypt.
- ACID-compliant database transactions.
- Inventory verification during order placement.
- Input validation and request size limiting.
- Consistent error handling.

---

## 🌱 Project Objectives

- Empower smallholder farmers through collective produce aggregation.
- Help farmers meet bulk purchasing requirements.
- Connect farmers with potential buyers.
- Improve transparency in agricultural produce trading.
- Reduce difficulties associated with fragmented agricultural supply.

---

## 🔮 Future Enhancements

- Online payment integration.
- Real-time notifications.
- In-app messaging between farmers and buyers.
- Live order tracking.
- AI-based crop price prediction.
- Weather-based agricultural recommendations.
- Mobile application using React Native.
- Multilingual support for regional farmers.

---

## 📄 Version

**Version:** 1.0.0

---

<p align="center">
  Built with ❤️ for empowering farmers and transforming agricultural trade.
</p>

<p align="center">
  🌾 <b>KishanSaathi – Together We Grow, Together We Sell.</b>
</p>
