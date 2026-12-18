<!-- PORTFOLIO
{
  "title": "SICAMAGRI",
  "summary": "Full-stack nursery and seed production management platform: seed lots, germination tests, production planning, inventory, real-time alerts and role-based access.",
  "image": "docs/screenshot.png",
  "tags": ["React 19", "Express 5", "MongoDB", "Socket.IO", "Vite", "Tailwind CSS", "JWT"],
  "demo": null,
  "featured": true,
  "status": "completed"
}
-->

<div align="center">

# 🌱 SICAMAGRI

**Nursery & Seed Production Management Platform**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io&logoColor=white)](https://socket.io)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**SICAMAGRI** is a modern web application for managing nurseries, seed lots, germination testing, production planning and inventory, built for agricultural professionals who need reliability and real-time visibility.

> ⚡ **From seed to harvest: track every stage of your nursery production lifecycle.**

![SICAMAGRI dashboard](docs/screenshot.png)

[✨ Features](#-features) • [📸 Screenshots](#-screenshots) • [🏗️ Architecture](#️-architecture) • [🛠️ Tech Stack](#️-tech-stack) • [🚀 Quick Start](#-quick-start) • [📁 Structure](#-project-structure) • [🗺️ Roadmap](#️-roadmap) • [🤝 Contact](#-contact)

</div>

---

## 🎯 About

Nursery operations involve many moving parts: seed reception, germination tests, sowing schedules, transfers between warehouses and harvest forecasting. SICAMAGRI brings all of it into one platform, with live notifications when something goes wrong and a role-based interface so each person sees only what they need.

**Who it is for:** nursery managers, agricultural engineers, field employees and auditors.

---

## ✨ Features

### 🌿 Nursery Management
- **Multi-nursery dashboard** with role-based access
- **Employee assignment** to specific nurseries with granular permissions
- **Central supervision** of all nurseries from a single view
- **Smart alerts** with automatic anomaly detection

### 📦 Seed Lots & Stock
- **Full lot lifecycle** from reception to production readiness
- **Germination testing** with pass/fail thresholds
- **Multi-warehouse stock** across several storage locations
- **Auto-generated codes** ready for physical inventory labels

### 📊 Production Planning
- **Calendar-based cycles** defined by sowing period
- **Automatic duration calculation** with min/max days and maturity windows
- **Overlap detection** between production cycles
- **Harvest forecasting** from sowing dates

### 🔔 Real-Time Notifications
- **WebSocket-powered** alerts for anomalies, stock depletion and transfers
- **Critical and warning levels** with sound notifications
- **Unread badge** shown in the browser tab title
- **In-memory queue** holding the last 50 events

### 👥 Role-Based Access Control

| Role | Permissions |
|------|-------------|
| **Admin** | Full access: users, cycles, all nurseries |
| **Ingénieur** | Production rules, lot management, nursery oversight |
| **Employé** | Daily operations: sowing, stock, transfers |
| **Visiteur** | Read-only dashboards and reports |

### 📈 Export & Reporting
- **Excel and PDF export** for the main modules
- **Real-time search and filters** on every view
- **Sortable tables** on any column
- **Full history** of operations

### 📱 Also Included
- Supplier directory for seed procurement
- Plant variety catalog with attributes
- Tracking of external seed withdrawals
- User profiles with preferences

---

## 📸 Screenshots

| Dashboard | Production Planning |
|-----------|---------------------|
| ![Dashboard](docs/screenshot.png) | ![Planning](docs/planning.png) |

| Seed Lots & Stock | Notifications |
|-------------------|---------------|
| ![Lots](docs/lots.png) | ![Notifications](docs/notifications.png) |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  FRONTEND (React 19 + Vite)                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐    │
│  │Dashboard │ │ Nursery  │ │  Lots &  │ │  Production  │    │
│  │  Views   │ │ Manager  │ │  Stock   │ │   Planning   │    │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘    │
│       └────────────┴────────────┴──────────────┘            │
│                  Axios (HTTP) · Socket.IO Client (WS)       │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────┼────────────────────────────────┐
│              BACKEND (Express 5 + Socket.IO)                │
│  ┌───────────────────────────────────────────────────────┐  │
│  │             REST API  /  WebSocket events             │  │
│  └──────────┬─────────────────────────────────┬──────────┘  │
│  ┌──────────▼──────────┐       ┌──────────────▼──────────┐  │
│  │ Controllers +       │       │ Socket service          │  │
│  │ Services (logic)    │       │ Real-time events        │  │
│  └──────────┬──────────┘       └─────────────────────────┘  │
│  ┌──────────▼──────────┐                                    │
│  │  Mongoose models    │                                    │
│  └──────────┬──────────┘                                    │
└─────────────┼───────────────────────────────────────────────┘
              │
┌─────────────▼───────────────────────────────────────────────┐
│                 MongoDB (Atlas or local)                    │
│   Users · Nurseries · Lots & Stock · Production rules       │
└─────────────────────────────────────────────────────────────┘
```

### 🔐 Security
- **JWT authentication** stored in httpOnly cookies, out of reach of XSS
- **Role-based middleware** for route-level authorization
- **Helmet** security headers (CSP, XSS, clickjacking protection)
- **Rate limiting** of 2,000 requests per 15 minutes per IP
- **Input validation** with payload size limits and sanitization

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 19 + Vite 6 | SPA with lazy-loaded, code-split pages |
| **UI** | Tailwind CSS + Lucide Icons | Responsive interface |
| **Charts** | Recharts | Production and activity charts |
| **State** | React Context | Global state |
| **Networking** | Axios + Socket.IO Client | REST API and real-time updates |
| **Backend** | Express 5 | REST API server |
| **Database** | MongoDB 7 + Mongoose 9 | Document storage |
| **Auth** | jsonwebtoken + bcryptjs | JWT and password hashing |
| **Real-time** | Socket.IO 4 | Live notifications |
| **Export** | ExcelJS + jsPDF | Excel and PDF export |

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** 18 or later
- **MongoDB** 6.0 or later (local or Atlas)
- **npm** 9 or later

### 1. Clone and install
```bash
git clone https://github.com/mohamederg25/sicamagri.git
cd sicamagri

cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure the environment
```bash
cp backend/.env.example backend/.env
```

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Backend port | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://localhost:27017/sicamagri` |
| `JWT_SECRET` | Secret used to sign tokens (use a long random value) | `change-me` |
| `NODE_ENV` | `development` or `production` | `development` |

### 3. Run the app

**Option A: launcher scripts**

| OS | Command |
|----|---------|
| Windows | Double-click `Start-Project.bat` |
| Linux / macOS | `./start.sh --dev` |

**Option B: manual (any OS)**
```bash
# Terminal 1: backend
cd backend
npm run seed      # load demo data
npm run dev       # http://localhost:5000

# Terminal 2: frontend
cd frontend
npm run dev       # http://localhost:5173
```

Then open **http://localhost:5173** 🎉

### 👤 Demo Accounts

| Email | Password | Role |
|-------|----------|------|
| `admin@test.com` | `password123` | Admin |
| `ingenieur1@test.com` | `password123` | Ingénieur |
| `employe1@test.com` | `password123` | Employé |
| `visitor1@test.com` | `password123` | Visiteur |

> ⚠️ These accounts are for local demos only. Run `npm run clear` and create real users before any production use.

---

## ☁️ Production Deployment (Ubuntu)

```bash
sudo ./install.sh        # installs Node.js 18, MongoDB and dependencies

cd /var/www
git clone https://github.com/mohamederg25/sicamagri.git
cd sicamagri
cp backend/.env.example backend/.env   # set NODE_ENV=production and a strong JWT_SECRET
./start.sh               # builds the frontend, seeds the DB, serves on port 5000
```

---

## 📖 Scripts Reference

| Command | Action |
|---------|--------|
| `./start.sh` | Build, seed and start (production) |
| `./start.sh --dev` | Start in development mode |
| `sudo ./install.sh` | Install system dependencies |
| `cd backend && npm run dev` | Backend with hot reload |
| `cd backend && npm run seed` | Seed demo data |
| `cd backend && npm run clear` | Clear all collections |
| `cd frontend && npm run dev` | Frontend dev server |
| `cd frontend && npm run build` | Production build |

---

## 📁 Project Structure

```
sicamagri/
├── backend/                 # Express API
│   ├── config/              # Database connection
│   ├── controllers/         # Route handlers
│   ├── middleware/          # Auth and error handling
│   ├── models/              # Mongoose schemas
│   ├── routes/              # API routes
│   ├── scripts/             # Seed and clear scripts
│   ├── services/            # Business logic and sockets
│   ├── utils/               # Helpers
│   └── server.js            # Entry point
├── frontend/                # React SPA
│   ├── src/
│   │   ├── api/             # Axios client
│   │   ├── components/      # Reusable UI
│   │   ├── context/         # Auth and app state
│   │   ├── hooks/           # Custom hooks
│   │   ├── pages/           # Code-split pages
│   │   ├── services/        # API wrappers
│   │   └── utils/           # Date, style and alert helpers
│   ├── index.html
│   └── vite.config.js
├── docs/                    # Screenshots used in this README
├── install.sh               # Server setup
├── start.sh                 # Launch script
├── Start-Project.bat        # Windows launcher
├── Start-Project.ps1        # PowerShell launcher
└── seed.sh                  # Standalone seed script
```

---

## 🗺️ Roadmap

- [x] Multi-nursery management with role-based access
- [x] Seed lot tracking and germination tests
- [x] Production planning with harvest forecasting
- [x] Real-time notifications
- [x] Excel and PDF export
- [ ] Automated test suite
- [ ] Docker and docker-compose setup
- [ ] Multi-language interface (FR / AR / EN)
- [ ] Mobile-friendly offline mode

---

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📬 Contact

<div align="center">

**SICAMAGRI** · Built with ❤️ for agricultural professionals

📧 [mohamed.erguez@gmail.com](mailto:mohamed.erguez@gmail.com)
🐙 [@mohamederg25](https://github.com/mohamederg25)
📄 Released under the MIT License. See [LICENSE](LICENSE).

⭐ *If you find this project useful, please give it a star!*

</div>
