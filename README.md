# AURA SEOUL — Fashion E-Commerce Platform

<p align="center">
  <strong>YOUR STYLE. YOUR RULES.</strong>
</p>

<p align="center">
  A modern fashion e-commerce platform inspired by Korean streetwear, Y2K aesthetics and contemporary fashion.
</p>

<p align="center">
  <a href="https://aura-seoul-five.vercel.app/">Live Website</a> •
  <a href="https://github.com/Adithya2788/aura-seoul">GitHub Repository</a>
</p>

---

## Project Overview

**AURA SEOUL** is a full-stack fashion e-commerce web application designed around a modern Korean streetwear shopping experience.

The platform combines an editorial-style storefront with shopping functionality, customer accounts, order management and an administrative dashboard.

It is built with React, TypeScript, Node.js and Express, with a focus on responsive design, reusable components and structured backend APIs.

## Live Demo

**Explore the website:** https://aura-seoul-five.vercel.app/

> The live frontend is deployed on Vercel. Backend services must be configured separately for the complete application functionality.

## Screenshots

### Homepage
![AURA SEOUL Homepage](assets/screenshots/homepage.png)

### Shopping Experience

![Shop Page](assets/screenshots/shop.png)

![Product Details](assets/screenshots/product-details.png)

![Shopping Cart](assets/screenshots/cart.png)

### Admin Dashboard

![Admin Dashboard](assets/screenshots/admin-dashboard.png)

## Features

### Customer Experience
- Modern fashion storefront
- Product browsing and category navigation
- New arrivals, trending products and best sellers
- Product search and quick-view functionality
- Product details and size guides
- Shopping cart management
- Wishlist functionality
- Customer registration and login
- Customer account dashboard
- Saved delivery addresses

### Shopping & Order Management
- Checkout interface
- Order placement
- Order confirmation
- Order history
- Order details and tracking
- Shipping and delivery information
- Coupon management functionality

**Note:** The project currently supports order placement and does not provide live online payment processing.

### Admin Dashboard
- Administrative login
- Dashboard overview
- Product management
- Category management
- Inventory management
- Order management
- Customer management
- Coupon management
- Website content management

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS, CSS |
| Routing | React Router |
| Icons | Lucide React |
| Backend | Node.js, Express.js |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| API Communication | REST APIs |
| Version Control | Git, GitHub |
| Frontend Deployment | Vercel |

## Project Architecture

The project follows a frontend-backend architecture with separate application directories.

```text
aura-seoul/
│
├── backend/
│   ├── data/
│   │   └── seedData.js
│   │
│   ├── src/
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   └── errorHandler.js
│   │   │
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── productRoutes.js
│   │   │   ├── categoryRoutes.js
│   │   │   ├── cartRoutes.js
│   │   │   ├── orderRoutes.js
│   │   │   ├── adminRoutes.js
│   │   │   └── ...
│   │   │
│   │   ├── db.js
│   │   └── server.js
│   │
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── types/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── assets/
│   └── screenshots/
│
├── .gitignore
├── package.json
└── README.md
```

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Adithya2788/aura-seoul.git
```

```bash
cd aura-seoul
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the `backend` directory.

Use `.env.example` as a reference.

Configure your own values for:

- PORT
- NODE_ENV
- JWT_SECRET
- FRONTEND_URL

Never publish your actual `.env` file or secret credentials.

### 4. Start the backend

From the backend directory:

```bash
npm start
```

The backend uses port 5000 by default.

### 5. Install frontend dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 6. Start the frontend

```bash
npm run dev
```

Vite will provide a local development URL, normally:

```text
http://localhost:5173
```

### 7. Build the frontend

To create a production build:

```bash
npm run build
```

## API Modules

The backend organizes API functionality into separate route modules.

| Module | Responsibility |
|---|---|
| Authentication | Registration, login and authentication |
| Products | Product-related operations |
| Categories | Category management |
| Cart | Shopping cart operations |
| Orders | Order placement and management |
| Addresses | Customer address management |
| Wishlist | Saved products |
| Reviews | Product reviews |
| Coupons | Coupon operations |
| Admin | Administrative operations |
| Content | Website content management |

## Security & Configuration

- Environment variables are used for configuration.
- `.env` files are excluded from version control.
- JWT-based authentication is implemented.
- Password hashing uses bcryptjs.
- Local database and customer data files are excluded from Git.

## Future Improvements

- Integrate a production-ready online payment gateway.
- Improve automated testing and API validation.
- Enhance deployment and production monitoring.
- Add more advanced analytics to the admin dashboard.
- Improve accessibility and performance.
- Expand automated order and inventory workflows.

## Author

**Adithya A.**

B.Tech Information Technology Student

- GitHub: [Adithya2788](https://github.com/Adithya2788)
- LinkedIn: [Adithya A.](https://linkedin.com/in/adithya-a-656b54306/)

---

<p align="center">
  <strong>AURA SEOUL — ATELIER 2026</strong>
  <br/>
  Your Style. Your Rules.
</p>
