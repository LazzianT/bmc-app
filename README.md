# HR & Purchasing Mobile Application

> Internal company mobile app for managing leave requests, purchase orders, and salary slips. Built with Ionic + Angular + Capacitor for Android & iOS.

[![Status](https://img.shields.io/badge/Status-Planning%20Phase%20Complete-brightgreen)](.)
[![License](https://img.shields.io/badge/License-Internal-blue)](.)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-lightblue)](.)

---

## 🎯 Overview

A comprehensive HR & Purchasing management system designed for internal company use. Employees can submit leave requests, manage purchase requests/orders, and access payslips. Managers approve requests from their direct reports. Admins have full visibility and system management capabilities.

**Key Features:**
- 🔐 Secure authentication via NIP (4-digit) + DOB password
- 📋 Leave/Izin request & approval workflow
- 📦 Purchase Request → Purchase Order workflow
- 💰 Instant payslip access
- 👥 Role-based access control (Employee / Manager / Admin)
- 📱 Cross-platform (Android, iOS, Web)

---

## 📱 Platform Support

| Platform | Status | Phase |
|----------|--------|-------|
| **Android** | Primary target | Phase 1+ |
| **iOS** | Roadmap | Phase 4+ |
| **Web (PWA)** | Optional | Phase 2+ |

---

## 🛠️ Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Mobile Frontend | Ionic + Angular + Capacitor | 8.x / 17.x / 6.x |
| Language | TypeScript | 5.x |
| Backend | Node.js + Express | 24.15+ / 4.21+ |
| Database | SQL Server | On-premise |
| Authentication | JWT + bcryptjs | 9.x / 2.4.x |

See [`TECHSTACK.md`](./TECHSTACK.md) for detailed architecture.

---

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| **[PRD.md](./PRD.md)** | Product requirements, features, user stories, acceptance criteria |
| **[TECHSTACK.md](./TECHSTACK.md)** | Technology stack, architecture, dependencies, setup |
| **[PLAN_DEVELOPMENT.md](./PLAN_DEVELOPMENT.md)** | Development roadmap, 4 phases, milestones, timeline |
| **[DEVELOPMENT_GUIDE.md](./DEVELOPMENT_GUIDE.md)** | Step-by-step environment setup, how to run locally |
| **[SECURITY_REQUIREMENTS.md](./SECURITY_REQUIREMENTS.md)** | Authentication, RBAC, data protection, threats & mitigations |
| **[DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)** | SQL Server schema, ERD, DDL scripts, seed data |
| **[API_CONTRACT.md](./API_CONTRACT.md)** | REST API endpoints, request/response format, examples |

**Start here:** [`PRD.md`](./PRD.md) for feature overview or [`DEVELOPMENT_GUIDE.md`](./DEVELOPMENT_GUIDE.md) for setup.

---

## 🚀 Quick Start

### Prerequisites
- Node.js v24.15.0+ ([Download](https://nodejs.org))
- npm v11+ (included with Node.js)
- Ionic CLI (`npm install -g @ionic/cli`)
- Android SDK tools (for APK building)
- Git

### Setup Development Environment

```bash
# 1. Clone repository
git clone https://github.com/yourusername/hr-mobile.git
cd hr-mobile

# 2. Install dependencies
cd app-mobile
npm install

# 3. Start development server
npm start
# Opens http://localhost:8100 in browser
```

### Test on HP Android (Same WiFi)

```bash
# Get your PC local IP
ipconfig

# On HP, open Chrome and visit:
# http://[your-local-ip]:8100
```

### Build APK for Android

```bash
# 1. Build production version
npm run build

# 2. Prepare Capacitor
npx cap copy android

# 3. Open in Android Studio
npx cap open android

# 4. In Android Studio: Build → Generate Signed Bundle/APK
```

See [`DEVELOPMENT_GUIDE.md`](./DEVELOPMENT_GUIDE.md) for detailed setup instructions.

---

## 📖 Project Structure

```
hr-mobile/
├── Documentation files (*.md)
│   ├── README.md                    ← You are here
│   ├── PRD.md
│   ├── TECHSTACK.md
│   └── ...
│
└── app-mobile/                      ← Ionic + Angular app (Phase 1+)
    ├── src/
    │   ├── app/
    │   │   ├── auth/                ← Login & auth guard
    │   │   ├── home/                ← Dashboard
    │   │   ├── leave/               ← Leave request module
    │   │   ├── payslip/             ← Salary slip module
    │   │   ├── purchase-request/    ← PR module
    │   │   ├── purchase-order/      ← PO module
    │   │   ├── models/              ← TypeScript interfaces
    │   │   ├── services/            ← Business logic (auth, mock data)
    │   │   └── shared/              ← Reusable components
    │   ├── assets/
    │   ├── theme/
    │   └── main.ts
    ├── android/                     ← Capacitor Android build
    ├── ios/                         ← Capacitor iOS build (macOS)
    ├── www/                         ← Production build output
    ├── package.json
    ├── angular.json
    └── ionic.config.json
```

---

## 🔐 Security

- ✅ Authentication via NIP + DOB password (bcrypt hashed)
- ✅ JWT tokens with 7-day expiry
- ✅ Role-based access control (RBAC) enforced
- ✅ Session timeout: 30 minutes inactivity
- ✅ No hardcoded secrets (use .env files)
- ✅ HTTPS in production

See [`SECURITY_REQUIREMENTS.md`](./SECURITY_REQUIREMENTS.md) for detailed security specifications.

---

## 📅 Development Roadmap

### Phase 1: UI/Frontend (2-3 weeks)
Build all mobile screens with mock data. Deliverable: Functional UI prototype.

### Phase 2: Backend Integration (2-3 weeks)
Implement Express API + SQL Server integration. Deliverable: End-to-end workflows with real data.

### Phase 3: Testing & Deployment (1-2 weeks)
Security audit, UAT, build APK for Play Store. Deliverable: Production-ready app.

### Phase 4: Post-Launch (Ongoing)
Monitor, maintain, implement Phase 2 features (push notifications, PDF export, analytics).

See [`PLAN_DEVELOPMENT.md`](./PLAN_DEVELOPMENT.md) for detailed timeline.

---

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run linter
npm run lint

# Build production
npm run build
```

---

## 📞 Support

- **Questions?** Check [`DEVELOPMENT_GUIDE.md`](./DEVELOPMENT_GUIDE.md) — FAQ & common issues
- **API Documentation?** See [`API_CONTRACT.md`](./API_CONTRACT.md)
- **Security?** See [`SECURITY_REQUIREMENTS.md`](./SECURITY_REQUIREMENTS.md)
- **Database?** See [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md)

---

## 👥 Team

| Role | Assigned | Status |
|------|----------|--------|
| Frontend Lead | (TBD) | Pending |
| Backend Lead | (TBD) | Pending |
| QA / Tester | (TBD) | Pending |
| Product Owner | (TBD) | Pending |

---

## 📋 Demo Users (Phase 1 Testing)

| NIP | Password | Role | Name |
|-----|----------|------|------|
| 1001 | 150595 | Employee | Andi Wijaya |
| 1002 | 200891 | Manager | Budi Santoso |
| 1003 | 101285 | Admin | Citra Dewi |

**Password format:** Date of birth (ddmmyy)

---

## 📄 License

Internal use only. For Anomaly Company.

---

## ✨ Status

- ✅ Documentation complete
- ✅ Architecture designed
- ⏳ Phase 1 development (UI) — Ready to start
- ⏳ Phase 2 development (Backend) — Roadmap
- ⏳ Phase 3 testing & deployment — Roadmap

**Last Updated:** 2026-08-28  
**Planning Status:** Complete — Ready for Phase 1 Implementation
