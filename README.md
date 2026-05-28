# ShopIQ — MERN E-Commerce

Full-stack e-commerce app: MongoDB + Express + React + Node.js

---

## 🚀 Quick Start

```bash
# 1. Install all dependencies (root + backend + frontend)
npm run install:all

# 2. Set up environment
cp backend/.env.example backend/.env
# Edit MONGO_URI (required), rest have defaults

# 3. Seed the database
npm run seed

# 4. Start dev server (backend + frontend simultaneously)
npm run dev
```

API runs on **http://localhost:5000**  
App runs on **http://localhost:3000**

---

## 🌱 Seed Commands

| Command | Action |
|---------|--------|
| `npm run seed` | Insert 12 products, 3 users, 4 coupons, 5 orders |
| `npm run seed:destroy` | Wipe all data |

---

## 🔑 Login Credentials (after seeding)

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@shopiq.com | Admin@1234 |
| Customer | priya@example.com | User@1234 |
| Customer | rahul@example.com | User@1234 |

---

## 🎟️ Coupon Codes

| Code | Type | Discount | Min Order |
|------|------|----------|-----------|
| WELCOME10 | % | 10% off | ₹999 |
| FLAT200 | Fixed | ₹200 off | ₹1,499 |
| SAVE500 | Fixed | ₹500 off | ₹4,999 |
| TECH15 | % | 15% off | ₹9,999 |

---

## 📁 Structure

```
shopiq/
├── backend/
│   ├── config/db.js             MongoDB connection
│   ├── controllers/             authController, productController, cartController,
│   │                            orderController, couponController, adminController, healthController
│   ├── data/seed.js             Seed script (npm run seed)
│   ├── middleware/              authMiddleware, errorMiddleware, validateMiddleware
│   ├── models/                  User, Product, Order, Cart, Coupon
│   ├── routes/                  auth, products, cart, orders, coupons, admin, health
│   ├── utils/                   generateToken, calcPrices
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
└── frontend/
    ├── public/index.html
    └── src/
        ├── components/
        │   ├── layout/Header.jsx
        │   ├── product/ProductCard.jsx
        │   ├── admin/AdminSidebar.jsx, ProductForm.jsx
        │   └── common/Loader, StatusChip, Badge, StarRating
        ├── pages/
        │   ├── HomePage, ProductsPage, ProductDetailPage
        │   ├── CartPage, CheckoutPage, OrdersPage
        │   ├── WishlistPage, ProfilePage, LoginPage, RegisterPage
        │   └── admin/ Dashboard, Products, Orders, Users
        ├── redux/
        │   ├── store.js
        │   └── slices/ authSlice, cartSlice, productSlice, orderSlice
        ├── utils/ api.js, helpers.js
        ├── App.jsx
        └── index.js
```

---

## 🛠️ API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | — | Register |
| POST | /api/auth/login | — | Login |
| GET | /api/auth/me | User | Profile |
| PUT | /api/auth/me | User | Update profile |
| PUT | /api/auth/wishlist/:id | User | Toggle wishlist |
| GET | /api/products | — | List (filter/sort/page/search) |
| GET | /api/products/:slug | — | Product detail |
| POST | /api/products | Admin | Create product |
| PUT | /api/products/:id | Admin | Update product |
| DELETE | /api/products/:id | Admin | Soft delete |
| POST | /api/products/:id/reviews | User | Add review |
| GET | /api/cart | — | Get cart |
| POST | /api/cart | — | Add to cart |
| PUT | /api/cart/:productId | — | Update qty |
| DELETE | /api/cart/:productId | — | Remove item |
| DELETE | /api/cart | — | Clear cart |
| POST | /api/orders | User | Place order (atomic) |
| GET | /api/orders/mine | User | My orders |
| GET | /api/orders/:id | User | Order detail |
| POST | /api/coupons/apply | — | Validate coupon |
| GET | /api/admin/stats | Admin | Dashboard stats |
| GET | /api/admin/orders | Admin | All orders |
| PUT | /api/admin/orders/:id/status | Admin | Update status |
| GET | /api/admin/users | Admin | All users |
| PUT | /api/admin/users/:id/toggle | Admin | Activate/deactivate |
| GET | /api/health | — | Health check |

---

## ⚙️ Environment Variables (backend/.env)

```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/shopiq
JWT_SECRET=your_secret_here
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:3000
```
