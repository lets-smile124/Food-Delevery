# 🍔 Tomato — Full-Stack Food Delivery Platform

A modern, full-stack food delivery platform built with the **MERN stack**, featuring **JWT & Email OTP authentication (via Brevo API), Stripe online payments, portion-based food pricing, customer & admin profile management, a multi-address book, dietary preferences, and a Gemini-powered AI culinary assistant**.

Customers can browse dishes by category or search, customize portion sizes (`Small`, `Medium`, `Large`), manage their cart with a compact floating quick-checkout bar, apply the first-order `NEW_USER` promo code (20% off), pay securely via Stripe Checkout, track orders, and manage their full profile. Administrators can manage menu items, update/remove customer orders, and configure store and manager details from a dedicated dashboard.

---

## 🚀 Features

### 👤 Customer Features

* 🔐 **JWT Authentication & Security** — Registration and login with 7-day JWT tokens (`Authorization`/custom `token` header) and `bcrypt` password hashing.
* 📧 **Email OTP Verification (Brevo API)** — 6-digit OTP verification (with 10-minute MongoDB TTL auto-expiry) for account registration and password resets, plus an automated **Welcome Email** featuring the `NEW_USER` discount code.
* 👤 **Customer Profile Management (`/profile`)**:
  * View and update personal details (full name, phone number, date of birth) and email verification status.
  * Upload or delete profile pictures (streamed to Cloudinary with Base64 Data URI fallback and initials placeholder).
  * Manage dietary preferences (`All` / `Veg` / `Non-Veg`), dietary restrictions, food allergies, notification toggles, and preferred language.
  * Account security controls: change password (with current password verification) and permanent account deletion.
* 📍 **Multiple Delivery Addresses** — Add, edit, delete, and set a default address categorized as `Home`, `Work`, or `Other` (house number, street, city, state, pincode, landmark, delivery instructions).
* 🍽️ **Portion Sizing & Food Details Modal** — Select `Small` (0.8x), `Medium` (1.0x), or `Large` (1.35x) portions per dish with compound cart keys (`${foodId}_${size}`).
* 🛒 **Smart Cart & Floating Cart Bar** — Optimistic UI updates synced to MongoDB, real-time totals (`CartCalculator`), and a sticky bottom quick-checkout bar (`FloatingCartBar`) that hides on checkout routes.
* 🎟️ **First-Time Promo Code (`NEW_USER`)** — Grants 20% off exclusively on a customer's first order, strictly verified server-side against prior paid/active orders in MongoDB.
* 💳 **Stripe Checkout & Verification** — Server-side Stripe Checkout session creation (INR to paise conversion) and payment verification on `/verify` (deletes cancelled/unpaid orders automatically).
* 📦 **Order Tracking & History Cleanup (`/myorders`)** — Track live order statuses (*Food Processing* → *Out for delivery* → *Delivered*) and remove delivered orders from personal history.
* 🤖 **AI Culinary Assistant** — Floating Gemini AI chat widget grounded on the live MongoDB food menu to prevent hallucinated dishes or prices.

### 👨‍💼 Administrator Features

* 📊 **Admin Dashboard (`admin/`)** — Dedicated React management console connected to the Express API.
* 🍔 **Menu Catalog Management** — Add dishes with image uploads (`multer.memoryStorage()` + Cloudinary), search/filter inventory, and remove dishes (automatically cleaning up Cloudinary/local images).
* 📦 **Order Fulfillment Console** — View all customer orders with itemized portion details and delivery addresses, filter by status, update order statuses live, and permanently delete orders.
* ⚙️ **Admin Profile & Store Settings (`/profile`)** — Manage manager info (name, email, phone, role), upload/delete admin avatar, configure restaurant details (name, tagline, store address, support email/phone, delivery time, delivery fee), and access security passcode validation.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| **Customer Frontend** | React 19, React Router DOM v7, Vite 8, Context API, Axios, Vanilla CSS |
| **Admin Dashboard** | React 19, React Router DOM v7, Vite 8, Axios, React Toastify |
| **Backend** | Node.js (ESM), Express.js v5 |
| **Database** | MongoDB Atlas, Mongoose v9 |
| **Authentication** | JSON Web Tokens (`jsonwebtoken`), `bcrypt`, `validator` |
| **Email Service** | Brevo Transactional Email REST API |
| **Media & Storage** | Cloudinary v2 API, Multer v2 (`memoryStorage`) |
| **Payments** | Stripe Checkout API |
| **AI Integration** | Google Gemini (`@google/genai`) with multi-model fallback |
| **Deployment** | Vercel (`vercel.json`, `_redirects`), Render |

---

## 🏗️ Project Architecture

The repository is organized into three decoupled packages:

```text
Tomato/
│
├── frontend/                         # Customer-facing React SPA (Vite)
│   ├── public/
│   │   ├── favicon.svg
│   │   ├── header_img.png
│   │   ├── icons.svg
│   │   └── _redirects
│   ├── src/
│   │   ├── assets/                   # Food photos, menu icons, logos & UI assets
│   │   ├── components/               # Reusable UI components
│   │   │   ├── AIAssistant/          # Floating AI chat assistant modal & trigger
│   │   │   ├── AIExperience/         # AI culinary showcase section
│   │   │   ├── AppDownload/          # Mobile app download CTA section
│   │   │   ├── ExploreMenu/          # Category filter carousel
│   │   │   ├── FloatingCartBar/      # Sticky bottom quick-cart preview & checkout bar
│   │   │   ├── FoodDetailModal/      # Dish modal with Small/Medium/Large portion picker
│   │   │   ├── FoodDisplay/          # Categorized & searchable food grid
│   │   │   ├── FoodItem/             # Individual dish card with cart count badge
│   │   │   ├── Footer/               # Brand footer with contact info & links
│   │   │   ├── GuestLanding/         # Landing view for unauthenticated visitors
│   │   │   ├── Header/               # Hero section with CTA
│   │   │   ├── LoginPopup/           # Auth modal (Login, Sign Up, OTP, Forgot Password)
│   │   │   ├── Navbar/               # Top navigation, search bar, cart badge & profile menu
│   │   │   └── ProtectedRoute/       # Auth guard opening LoginPopup when unauthenticated
│   │   ├── context/
│   │   │   └── StoreContext.jsx      # Global state (food list, cart, JWT token, promo, profile)
│   │   ├── pages/                    # Routed pages
│   │   │   ├── Cart/                 # Bag review, NEW_USER promo code & celebration animation
│   │   │   ├── Home/                 # Home landing & menu catalog
│   │   │   ├── MyOrders/             # Order tracking & delivered order deletion
│   │   │   ├── PlaceOrder/           # Checkout delivery form validation & Stripe redirect
│   │   │   ├── Profile/              # Tabbed dashboard (Profile, Addresses, Orders, Preferences, Security)
│   │   │   └── Verify/               # Stripe redirect verification handler
│   │   ├── services/                 # OOP Axios service layer
│   │   │   ├── AIService.js          # /api/ai client
│   │   │   ├── BaseApiService.js     # Base Axios instance & auth header helper
│   │   │   ├── CartService.js        # /api/cart client
│   │   │   ├── FoodPricingService.js # Portion multipliers (0.8x / 1.0x / 1.35x) & cart keys
│   │   │   ├── FoodService.js        # /api/food client
│   │   │   ├── OrderService.js       # /api/order client
│   │   │   └── UserService.js        # /api/user client
│   │   ├── utils/
│   │   │   └── CartCalculator.js     # Subtotal, quantity & detailed cart breakdown utilities
│   │   ├── App.jsx                   # Route configuration
│   │   ├── App.css
│   │   ├── index.css                 # Global styles & CSS variables
│   │   └── main.jsx                  # React root entry point
│   ├── .env                          # VITE_API_URL
│   ├── package.json
│   ├── vercel.json
│   └── vite.config.js
│
├── admin/                            # Administrative Management Dashboard (Vite)
│   ├── public/
│   │   ├── favicon.svg
│   │   └── icons.svg
│   ├── src/
│   │   ├── assets/                   # Admin UI icons & assets
│   │   ├── components/
│   │   │   ├── Navbar/               # Admin header with dynamic manager avatar pill
│   │   │   └── Sidebar/              # Navigation sidebar (Add, List, Orders, Admin Profile)
│   │   ├── pages/
│   │   │   ├── Add/                  # Add new food item with image preview upload
│   │   │   ├── List/                 # Menu inventory search, filter & delete
│   │   │   ├── Orders/               # Order fulfillment filters, status updates & removal
│   │   │   └── Profile/              # AdminProfile.jsx & CSS (Manager, Store, Security)
│   │   ├── App.jsx                   # Admin routes (/add, /list, /orders, /profile)
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   ├── vercel.json
│   └── vite.config.js
│
└── backend/                          # Node.js & Express REST API Server
    ├── config/
    │   ├── cloudinary.js             # Cloudinary SDK initialization
    │   ├── db.js                     # Singleton MongoDB Atlas connection
    │   └── uploadToCloudinary.js     # Cloudinary upload helper
    ├── controlers/                   # OOP Express controllers (extending BaseController)
    │   ├── adminController.js        # Admin profile, store config, avatar & security
    │   ├── aiController.js           # Live menu context loading & Gemini chat handler
    │   ├── BaseController.js         # Standardized sendSuccess / sendError / handleError
    │   ├── cartControler.js          # Cart add, remove & get handlers
    │   ├── foodControlers.js         # Food add, list & remove handlers
    │   ├── orderControler.js         # Order place, Stripe session, verify, promo & delete
    │   └── userControlers.js         # Auth, OTP, profile, addresses, preferences & security
    ├── middleware/
    │   └── auth.js                   # JWT verification middleware (req.headers.token)
    ├── models/                       # Mongoose schemas
    │   ├── adminModel.js             # Admin manager & storefront operational settings
    │   ├── foodModels.js             # Food dish schema
    │   ├── orderModel.js             # Order schema (items, amount, address, status, payment)
    │   ├── otpModel.js               # OTP schema with 600s MongoDB TTL index
    │   └── userModel.js              # User schema (profile, addresses, preferences, cartData)
    ├── routes/                       # Express routers
    │   ├── adminRoute.js             # /api/admin
    │   ├── aiRoute.js                # /api/ai
    │   ├── cartRoute.js              # /api/cart
    │   ├── foodRoute.js              # /api/food
    │   ├── orderRoute.js             # /api/order
    │   └── userRoute.js              # /api/user
    ├── services/                     # Third-party integration services
    │   ├── AIService.js              # Google Gemini prompt builder & model fallback
    │   ├── EmailService.js           # Brevo REST API OTP & welcome email templates
    │   └── MediaService.js           # Cloudinary stream upload & URL/local cleanup
    ├── uploads/                      # Local static image directory (/images)
    ├── App.js                        # Express app class, middleware & route mounting
    ├── server.js                     # Env loader & server startup
    ├── .env                          # Backend environment secrets
    └── package.json
```

---

## 🔐 Authentication & Email OTP Flow

```text
User Registration / Forgot Password
                 ↓
      POST /api/user/send-otp
                 ↓
   6-digit OTP upserted to MongoDB (600s TTL)
                 ↓
 Brevo API emails OTP (deletes OTP on failure)
                 ↓
User submits OTP (+ password) to /register or /reset-password
                 ↓
OTP verified & deleted → Password hashed with bcrypt
                 ↓
     7-day JWT issued (+ Welcome Email sent)
                 ↓
Client attaches token header → authMiddleware verifies JWT
```

---

## 🛒 Cart, Portions & Checkout Flow

```text
Browse Menu → Select Portion (Small / Medium / Large)
                 ↓
  Optimistic Cart Update + POST /api/cart/add
                 ↓
Review Cart → Validate "NEW_USER" (POST /api/order/validate-promo)
                 ↓
PlaceOrder Form → Validate Mandatory (*) Fields
                 ↓
POST /api/order/place → Re-verify promo & create Stripe Session
                 ↓
Customer Pays on Stripe → Redirect to /verify?success=...&orderId=...
                 ↓
POST /api/order/verify → Mark payment: true (or delete if cancelled)
```

---

## 🔌 REST API Reference

### 👤 User & Profile Endpoints (`/api/user`)

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | :---: |
| `POST` | `/api/user/register` | Register new user with verified OTP | No |
| `POST` | `/api/user/login` | Authenticate user and receive 7-day JWT | No |
| `POST` | `/api/user/send-otp` | Send 6-digit OTP (`register` or `forgot_password`) | No |
| `POST` | `/api/user/verify-otp` | Validate an OTP code | No |
| `POST` | `/api/user/reset-password` | Reset password with verified OTP | No |
| `GET` | `/api/user/profile` | Retrieve authenticated user profile | **Yes** |
| `POST` | `/api/user/update-profile` | Update name, phone, DOB, and address | **Yes** |
| `POST` | `/api/user/upload-avatar` | Upload avatar (`avatar` file field, max 5MB) | **Yes** |
| `POST` | `/api/user/delete-avatar` | Remove user avatar (`avatar: ""`) | **Yes** |
| `POST` | `/api/user/address/add` | Add delivery address to `addresses` array | **Yes** |
| `POST` | `/api/user/address/update` | Update existing address by `addressId` | **Yes** |
| `POST` | `/api/user/address/delete` | Delete address by `addressId` | **Yes** |
| `POST` | `/api/user/address/default` | Set an address as default | **Yes** |
| `POST` | `/api/user/preferences` | Update dietary, allergy & notification preferences | **Yes** |
| `POST` | `/api/user/change-password` | Change password with current password check | **Yes** |
| `POST` | `/api/user/delete-account` | Permanently delete account with password confirmation | **Yes** |

### 👨‍💼 Admin Endpoints (`/api/admin`)

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | :---: |
| `GET` | `/api/admin/profile` | Fetch (or initialize) admin & store profile | No |
| `POST` | `/api/admin/update-profile` | Update manager & storefront operational settings | No |
| `POST` | `/api/admin/upload-avatar` | Upload admin avatar (`avatar` file field, max 5MB) | No |
| `POST` | `/api/admin/delete-avatar` | Remove admin avatar | No |
| `POST` | `/api/admin/security` | Validate/update admin security credentials | No |

### 🍔 Food Catalog Endpoints (`/api/food`)

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | :---: |
| `POST` | `/api/food/add` | Add food item with Cloudinary image upload (`image`) | No |
| `GET` | `/api/food/list` | Retrieve all food items | No |
| `POST` | `/api/food/remove` | Remove food item & delete associated image | No |

### 🛒 Cart Endpoints (`/api/cart`)

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | :---: |
| `POST` | `/api/cart/add` | Increment item/portion quantity in `cartData` | **Yes** |
| `POST` | `/api/cart/remove` | Decrement item/portion quantity in `cartData` | **Yes** |
| `POST` | `/api/cart/get` | Retrieve user's saved `cartData` | **Yes** |

### 📦 Order & Promo Endpoints (`/api/order`)

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | :---: |
| `POST` | `/api/order/place` | Create order, enforce promo & create Stripe session | **Yes** |
| `POST` | `/api/order/verify` | Confirm payment (`payment: true`) or delete unpaid order | No |
| `POST` | `/api/order/userorders` | Retrieve authenticated customer's orders | **Yes** |
| `POST` | `/api/order/user-remove` | Delete a `"Delivered"` order from customer history | **Yes** |
| `POST` | `/api/order/validate-promo` | Validate `NEW_USER` first-order 20% discount | **Yes** |
| `GET` | `/api/order/list` | Retrieve all customer orders for admin panel | No |
| `POST` | `/api/order/status` | Update order fulfillment status | No |
| `POST` | `/api/order/remove` | Permanently remove any order (Admin) | No |

### 🤖 AI Culinary Assistant Endpoints (`/api/ai`)

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | :---: |
| `POST` | `/api/ai/chat` | Generate live-menu grounded recommendations via Gemini | No |

---

## ⚙️ Environment Variables

### Backend Configuration (`backend/.env`)

```env
PORT=4000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_jwt_secret_key
STRIPE_SECRET_KEY=your_stripe_secret_key
FRONTEND_URL=http://localhost:5173

# Brevo Transactional Email API (OTPs & Welcome Emails)
BREVO_API_KEY=your_brevo_api_key
BREVO_SENDER_EMAIL=your_verified_sender_email
BREVO_SENDER_NAME=Tomato Food Delivery

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key

# Cloudinary Media Storage
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

### Frontend Configuration (`frontend/.env`)

```env
VITE_API_URL=http://localhost:4000
```

---

## 🚀 Getting Started

### Prerequisites

* **Node.js** (v18+ recommended)
* **MongoDB Atlas** cluster (or local MongoDB instance)
* **Stripe** test API secret key
* **Brevo** API key & verified sender email
* **Google Gemini** API key
* **Cloudinary** credentials

### 1. Clone the Repository

```bash
git clone https://github.com/lets-smile124/Food-Delevery.git
cd Food-Delevery
```

### 2. Setup and Run Backend

```bash
cd backend
npm install
npm run server
```

Backend runs at `http://localhost:4000`.

### 3. Setup and Run Customer Frontend

```bash
cd ../frontend
npm install
npm run dev
```

Customer frontend runs at `http://localhost:5173`.

### 4. Setup and Run Admin Dashboard

```bash
cd ../admin
npm install
npm run dev
```

Admin dashboard runs at `http://localhost:5174`.

---

## 🔒 Security Practices

* **Hashed Passwords:** Stored using `bcrypt` with 10 salt rounds; never returned in profile responses (`.select("-password")`).
* **JWT Authorization:** Protected endpoints validate tokens via `authMiddleware` and derive `userId` from the verified token payload.
* **OTP Expiration & Cleanup:** OTPs auto-expire in 10 minutes (`expires: 600`), roll back if email dispatch fails, and are deleted immediately after use.
* **Server-Side Promo Enforcement:** `NEW_USER` discount eligibility is re-verified in MongoDB inside `placeOrder` to prevent client tampering.
* **Owner & Status Guards:** Customers can only delete orders they own whose status is `"Delivered"`.

---

## 📄 License

This project is licensed under the **MIT License**.

---

**Made with ❤️ and modern MERN architecture.**
