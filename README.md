# 🚀 Kickstarter Clone — MERN Backend Boilerplate

A production-ready Node.js/Express/MongoDB backend for a Kickstarter-like crowdfunding platform.

---

## 📁 Project Structure

```
src/
├── config/
│   ├── db.js              # MongoDB connection
│   ├── logger.js          # Winston logger
│   └── cloudinary.js      # Cloudinary + Multer setup
├── controllers/
│   ├── authController.js  # Auth logic
│   ├── projectController.js
│   ├── paymentController.js
│   └── controllers.js     # User, Category, Reward, Comment, Update, Search, Notification, Admin
├── middleware/
│   ├── auth.js            # JWT protect, optionalAuth, restrictTo
│   └── errorHandler.js    # Global error handler
├── models/
│   ├── User.js
│   ├── Project.js
│   └── index.js           # Reward, Pledge, Category, Comment, Update, Notification
├── routes/
│   ├── authRoutes.js
│   ├── projectRoutes.js
│   ├── userRoutes.js
│   ├── paymentRoutes.js
│   ├── categoryRoutes.js
│   ├── rewardRoutes.js
│   ├── commentRoutes.js
│   ├── updateRoutes.js
│   ├── searchRoutes.js
│   ├── notificationRoutes.js
│   ├── pledgeRoutes.js
│   └── adminRoutes.js
├── utils/
│   ├── AppError.js        # Custom error class
│   ├── catchAsync.js      # Async error wrapper
│   ├── helpers.js         # JWT, email, pagination, APIFeatures
│   └── seeder.js          # DB seeder
├── validators/
│   └── validators.js      # express-validator rules
└── server.js              # App entry point
```

---

## ⚙️ Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
# Fill in your values
```

### 3. Seed the database
```bash
node src/utils/seeder.js
```

### 4. Start the server
```bash
# Development
npm run dev

# Production
npm start
```

---

## 🔗 API Endpoints

### Auth — `/api/v1/auth`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Register new user |
| POST | `/login` | Login |
| POST | `/logout` | Logout (clears cookies) |
| GET | `/me` | Get current user (protected) |
| GET | `/verify-email/:token` | Verify email |
| POST | `/forgot-password` | Send reset email |
| PATCH | `/reset-password/:token` | Reset password |
| POST | `/refresh-token` | Refresh access token |
| PATCH | `/change-password` | Change password (protected) |

### Projects — `/api/v1/projects`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List all live projects |
| GET | `/featured` | Featured projects |
| GET | `/my-projects` | Creator's projects (protected) |
| GET | `/category/:slug` | Projects by category |
| GET | `/:slug` | Single project by slug |
| POST | `/` | Create project (protected) |
| PUT | `/:id` | Update project (protected) |
| DELETE | `/:id` | Delete project (protected) |
| PATCH | `/:id/launch` | Submit for review (protected) |
| PATCH | `/:id/save` | Save/unsave project (protected) |

### Payments — `/api/v1/payments`
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/create-intent` | Create Stripe payment intent |
| GET | `/my-pledges` | Backer's pledge history |
| POST | `/refund/:pledgeId` | Initiate refund |
| POST | `/webhook` | Stripe webhook (raw body) |

### Categories — `/api/v1/categories`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | All categories |
| GET | `/:slug` | Category by slug |
| POST | `/` | Create category (admin) |

### Rewards — `/api/v1/rewards/:projectId`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Project rewards |
| POST | `/` | Create reward (creator) |
| PUT | `/:id` | Update reward (creator) |
| DELETE | `/:id` | Delete reward (creator) |

### Comments — `/api/v1/comments/:projectId`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Project comments (paginated) |
| POST | `/` | Add comment (protected) |
| DELETE | `/:id` | Delete comment (protected) |

### Updates — `/api/v1/updates/:projectId`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Project updates |
| POST | `/` | Post update (creator) |

### Search — `/api/v1/search`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/?q=query` | Full-text search with filters |

### Notifications — `/api/v1/notifications`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | User notifications |
| PATCH | `/read` | Mark as read |

### Admin — `/api/v1/admin`
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/dashboard` | Platform stats |
| GET | `/projects/pending` | Projects awaiting review |
| PATCH | `/projects/:id/review` | Approve/reject/suspend project |

---

## 🔐 Authentication

JWT-based auth with access + refresh tokens.  
Tokens are sent as `Bearer` in the `Authorization` header **or** via `httpOnly` cookies.

**User Roles:** `user` → `creator` → `admin`

---

## 💳 Payment Flow (Stripe)

1. Client calls `POST /payments/create-intent`
2. Backend creates a Stripe `PaymentIntent` and returns `clientSecret`
3. Client confirms payment with Stripe.js using `clientSecret`
4. Stripe sends webhook → `/api/v1/payments/webhook`
5. Webhook updates pledge status, project funding, sends notifications

---

## 🛡️ Security Features

- Helmet (HTTP headers)
- Rate limiting (global + auth-specific)
- MongoDB injection prevention (`express-mongo-sanitize`)
- XSS protection (`xss-clean`)
- CORS with whitelist
- bcrypt password hashing
- Input validation (`express-validator`)
- `httpOnly` cookies for tokens

---

## 🌱 Default Admin Credentials (after seeding)
```
Email: admin@kickstarter.dev
Password: Admin@1234
```
> ⚠️ Change these immediately in production!

---

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT + bcrypt |
| Payments | Stripe |
| File Upload | Cloudinary + Multer |
| Email | Nodemailer |
| Logging | Winston + Morgan |
| Validation | express-validator |
