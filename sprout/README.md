# 🌱 Sprout – Personal Finance App

A full-stack MERN personal finance tracker with JWT authentication.  
Track income & expenses, set monthly budgets, and visualize trends.

---

## 📁 Project Structure

```
sprout/
├── backend/          ← Node.js + Express + MongoDB API
└── frontend/         ← React app
```

---

## ⚙️ Prerequisites — Install These First

| Tool | Version | Download |
|------|---------|----------|
| Node.js | v18+ | https://nodejs.org |
| npm | v9+ | comes with Node |
| MongoDB | v6+ | https://www.mongodb.com/try/download/community |

> **Tip:** You can use MongoDB Atlas (free cloud DB) instead of local MongoDB.

---

## 🚀 Setup & Run

### 1. Backend

```bash
cd backend

# Install dependencies
npm install

# Create your .env file
cp .env.example .env
# Then edit .env and set your MONGO_URI and JWT_SECRET

# Start development server
npm run dev
```

Backend runs at: **http://localhost:5000**

#### Backend `.env` values:
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/sprout
JWT_SECRET=any_long_random_string_here
JWT_EXPIRES_IN=1h
NODE_ENV=development
```

---

### 2. Frontend

Open a **new terminal**:

```bash
cd frontend

# Install dependencies
npm install

# Create your .env file
cp .env.example .env
# Edit if your backend runs on a different port

# Start React app
npm start
```

Frontend runs at: **http://localhost:3000**

---

## 📦 Dependencies

### Backend
| Package | Purpose |
|---------|---------|
| express | Web framework |
| mongoose | MongoDB ODM |
| jsonwebtoken | JWT auth tokens |
| bcryptjs | Password hashing |
| cors | Cross-origin requests |
| dotenv | Environment variables |
| nodemon | Auto-restart in dev |

### Frontend
| Package | Purpose |
|---------|---------|
| react | UI library |
| react-router-dom | Client-side routing |
| axios | HTTP requests to API |
| recharts | Charts (pie, bar) |

---

## 🔑 API Endpoints

### Auth
| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/auth/signup | Register new user |
| POST | /api/auth/login | Login, returns JWT |
| GET | /api/auth/me | Get current user (protected) |

### Transactions (all protected)
| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/transactions | Get all (with filters) |
| POST | /api/transactions | Create transaction |
| PUT | /api/transactions/:id | Update transaction |
| DELETE | /api/transactions/:id | Delete transaction |

### Budgets (all protected)
| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/budgets?month=2026-04 | Get budgets for month |
| POST | /api/budgets | Create budget |
| DELETE | /api/budgets/:id | Delete budget |

---

## 🌐 Using MongoDB Atlas (Cloud — no local install needed)

1. Go to https://cloud.mongodb.com → Create free account
2. Create a free M0 cluster
3. Click **Connect** → **Drivers** → copy the connection string
4. Replace `MONGO_URI` in your `.env`:
   ```
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/sprout
   ```

---

## ✅ Quick Start Checklist

- [ ] Node.js installed (`node -v`)
- [ ] MongoDB running locally OR Atlas URI ready
- [ ] `backend/.env` created from `.env.example`
- [ ] `npm install` done in `/backend`
- [ ] `npm install` done in `/frontend`
- [ ] Backend started (`npm run dev` in `/backend`)
- [ ] Frontend started (`npm start` in `/frontend`)
- [ ] Open http://localhost:3000 → Sign up → Start tracking!
