# Technology Stack Documentation
## HR & Purchasing Mobile Application

**Version:** 1.0  
**Last Updated:** 2026-08-28  
**Platform:** Android, iOS, Web (PWA)

---

## 1. Overview

**Single codebase** untuk Android, iOS, dan Web menggunakan **Ionic Framework + Angular + Capacitor**.

```
┌─────────────────────────────────────┐
│   Ionic + Angular (TypeScript)      │  ← UI/Frontend (Phase 1: Current)
│   ├─ Capacitor Bridge               │
│   └─ Responsive Web Design          │
└────────────┬────────────────────────┘
             │ HTTPS/REST JSON
             ▼
┌─────────────────────────────────────┐
│   Node.js + Express (Backend)       │  ← Phase 2 (Roadmap)
│   ├─ mssql driver                   │
│   └─ JWT Authentication             │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│   SQL Server (On-Premise)           │  ← Existing (No Phase)
│   ├─ Employees                      │
│   ├─ Leave Requests                 │
│   ├─ Purchase Requests              │
│   ├─ Purchase Orders                │
│   └─ Payslips                       │
└─────────────────────────────────────┘
```

---

## 2. Frontend Stack (Phase 1 — Current)

### 2.1 Core Framework
| Tool | Version | Purpose |
|------|---------|---------|
| **Ionic** | 8.x (latest) | UI framework + build tooling |
| **Angular** | 17.x (latest) | Frontend framework |
| **TypeScript** | 5.2+ | Programming language |
| **Capacitor** | 6.x | Mobile bridge (Android/iOS) |
| **Node.js** | 24.14 LTS | Runtime (already installed ✓) |
| **npm** | 11.11.0 | Package manager (already installed ✓) |

### 2.2 UI & Styling
| Package | Version | Purpose |
|---------|---------|---------|
| `@ionic/angular` | 8.x | Ionic components (buttons, forms, modal, list, etc.) |
| `@angular/material` | Optional (phase 2) | Additional Material Design components |
| `scss` | Built-in | Styling (Ionic uses SCSS by default) |
| `Ionic CSS Variables` | 8.x | Theme customization (colors, spacing) |

**Why Ionic UI components:**
- Pre-built, mobile-optimized (form, modal, list, card, badge, spinner, toast, alert)
- Consistent look across Android/iOS
- Touch-friendly sizing
- Accessibility built-in

### 2.3 Navigation
| Package | Version | Purpose |
|---------|---------|---------|
| `@angular/router` | 17.x | Client-side routing |
| `@ionic/angular/router` | 8.x | Ionic routing extensions (stack nav, tabs) |

**Route structure:**
```
/
├── /auth
│   └── /login
├── /home (protected)
├── /leave
│   ├── /apply
│   ├── /history
│   └── /approval (manager only)
├── /payslip
├── /purchase-request
│   ├── /apply
│   ├── /history
│   └── /approval (manager only)
├── /purchase-order
│   ├── /apply
│   ├── /history
│   └── /approval (manager only)
└── /settings (admin)
```

### 2.4 HTTP Client & State Management
| Package | Version | Purpose |
|---------|---------|---------|
| `@angular/common/http` | 17.x | HTTP requests to backend API (phase 2) |
| `rxjs` | 7.x | Reactive programming (Observables) |
| `@ngrx/store` | Optional (phase 2) | State management (if complexity grows) |

**Phase 1:** Mock service returns hardcoded data via `of()` (RxJS Observable)  
**Phase 2:** HttpClient calls Express backend API

### 2.5 Form Validation & Input
| Package | Version | Purpose |
|---------|---------|---------|
| `@angular/forms` | 17.x | Reactive/template-driven forms |
| `@ionic/angular` | 8.x | Ionic form controls (input, select, date picker) |

**Validation approach:**
- Client-side validators (required, email, minLength, custom)
- Error messages display per field
- Submit button disabled until form valid

### 2.6 Date & Time Handling
| Package | Version | Purpose |
|---------|---------|---------|
| `date-fns` | 3.x | Date manipulation (parse, format, diff, working days calc) |
| Ionic `ion-datetime` | 8.x | Mobile date/time picker UI component |

**Why date-fns over moment.js:**
- Smaller bundle size
- Tree-shakeable (better for mobile)
- Modern API

### 2.7 HTTP Interceptors & Error Handling
| Package | Version | Purpose |
|---------|---------|---------|
| `@angular/common/http` Interceptor | 17.x | Add auth headers, handle errors |
| Custom error handler | — | Toast/alert for network errors |

**Interceptor responsibilities (phase 2):**
- Add `Authorization: Bearer <jwt_token>` to all requests
- Intercept 401 → redirect to login
- Intercept 500 → show error toast

### 2.8 Icons & Assets
| Package | Version | Purpose |
|---------|---------|---------|
| `ionicons` | 7.x | Icon library (built-in with Ionic) |
| Custom SVG/PNG assets | — | Logo, illustrations |

---

## 3. Backend Stack (Phase 2 — Roadmap)

### 3.1 Core
| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | 24.14 LTS (already on system ✓) | Runtime |
| **Express** | 4.18.x | Web framework |
| **TypeScript** | 5.2+ | Language (optional but recommended) |

### 3.2 Database Driver
| Package | Version | Purpose |
|---------|---------|---------|
| `mssql` | 10.x | SQL Server connector |
| `tedious` | 17.x | Underlying protocol (used by mssql) |

**Connection string format:**
```
Server=<server>;Database=<db>;User Id=<user>;Password=<pwd>;Encrypt=true;TrustServerCertificate=true;
```

**Stored in `.env` (not committed):**
```
DB_SERVER=your-sql-server-host
DB_USER=sa
DB_PASSWORD=***
DB_NAME=hr_app
DB_PORT=1433
```

### 3.3 Authentication & Security
| Package | Version | Purpose |
|---------|---------|---------|
| `jsonwebtoken` | 9.x | Generate & verify JWT tokens |
| `bcryptjs` | 2.4.x | Password hashing (never plaintext) |
| `dotenv` | 16.x | Load env variables from `.env` |
| `cors` | 2.8.x | Cross-Origin Resource Sharing |

**Login credentials:**
- **NIP (Nomor Induk Pegawai):** 4-digit unique identifier per employee
- **Password:** Tanggal Lahir format `ddmmyy` (e.g., "280826" for born 28-Aug-2026)
- Example login: NIP="1234", Password="150595"

**JWT implementation:**
- Secret key stored in `.env`
- Token expires in 7 days (or 24 hours for higher security)
- Payload: `{ nip, role, manager_id, department_id, exp }`
- Refresh token pattern optional (phase 2 or 3)

### 3.4 Request Validation & Middleware
| Package | Version | Purpose |
|---------|---------|---------|
| `joi` or `express-validator` | Latest | Input validation (emails, length, type) |
| Custom middleware | — | Role-based authorization (verifyToken, requireRole) |

### 3.5 Logging & Monitoring
| Package | Version | Purpose |
|---------|---------|---------|
| `winston` or `pino` | Latest | Structured logging |
| `morgan` | 1.10.x | HTTP request logging |

---

## 4. Database (SQL Server On-Premise)

### 4.1 Schema

**Table: departments**
```sql
CREATE TABLE departments (
  id INT PRIMARY KEY IDENTITY(1,1),
  name NVARCHAR(100) NOT NULL,
  parent_department_id INT FOREIGN KEY REFERENCES departments(id),
  description NVARCHAR(255),
  is_active BIT DEFAULT 1,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE()
);
```
*Tree structure — parent_department_id allows nested departments (e.g., IT > Backend > Senior Backend)*

**Table: employees**
```sql
CREATE TABLE employees (
  id INT PRIMARY KEY IDENTITY(1,1),
  nip NVARCHAR(20) UNIQUE NOT NULL, -- 4-digit format
  password_hash NVARCHAR(255) NOT NULL, -- hash of ddmmyy (birthdate)
  name NVARCHAR(100) NOT NULL,
  birthdate DATE NOT NULL, -- used for password validation
  position NVARCHAR(100),
  department_id INT NOT NULL FOREIGN KEY REFERENCES departments(id),
  role NVARCHAR(20) -- 'employee', 'manager', 'admin'
  manager_id INT FOREIGN KEY REFERENCES employees(id), -- direct manager (head of dept or supervisor)
  is_active BIT DEFAULT 1,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE()
);
```
*Manager approval: requests from employee go to their direct manager (manager_id)*

**Table: leave_requests**
```sql
CREATE TABLE leave_requests (
  id INT PRIMARY KEY IDENTITY(1,1),
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  type NVARCHAR(50) -- 'cuti_tahunan', 'izin_pribadi', 'sakit', 'cuti_darurat'
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  duration INT, -- calculated working days
  reason NVARCHAR(500) NOT NULL,
  attachment_url NVARCHAR(500), -- file path / URL
  status NVARCHAR(20) -- 'pending', 'approved', 'rejected', 'cancelled'
  approved_by INT FOREIGN KEY REFERENCES employees(id), -- direct manager who approved
  approval_date DATETIME,
  rejection_reason NVARCHAR(500),
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE()
);
```
*Approval: only direct manager (employee.manager_id) can approve; admin is view-only*

**Table: purchase_requests**
```sql
CREATE TABLE purchase_requests (
  id INT PRIMARY KEY IDENTITY(1,1),
  pr_number NVARCHAR(20) UNIQUE, -- auto-generated PR-YYYY-MM-XXXXX
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  item_description NVARCHAR(200) NOT NULL,
  quantity INT NOT NULL,
  estimated_cost DECIMAL(15,2) NOT NULL,
  category NVARCHAR(50), -- 'office_supply', 'equipment', 'software', 'services', 'other'
  business_reason NVARCHAR(500) NOT NULL,
  attachment_url NVARCHAR(500),
  status NVARCHAR(20), -- 'pending', 'approved', 'rejected', 'po_created'
  approved_by INT FOREIGN KEY REFERENCES employees(id), -- direct manager
  approval_date DATETIME,
  rejection_reason NVARCHAR(500),
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE()
);
```

**Table: purchase_orders**
```sql
CREATE TABLE purchase_orders (
  id INT PRIMARY KEY IDENTITY(1,1),
  po_number NVARCHAR(20) UNIQUE, -- auto-generated PO-YYYY-MM-XXXXX
  pr_id INT NOT NULL FOREIGN KEY REFERENCES purchase_requests(id),
  created_by INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  vendor NVARCHAR(200) NOT NULL,
  total_amount DECIMAL(15,2) NOT NULL,
  delivery_date DATE,
  notes NVARCHAR(500),
  status NVARCHAR(20), -- 'draft', 'pending', 'approved', 'sent', 'delivered', 'cancelled'
  approved_by INT FOREIGN KEY REFERENCES employees(id), -- direct manager
  approval_date DATETIME,
  rejection_reason NVARCHAR(500),
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE()
);
```

**Table: payslips**
```sql
CREATE TABLE payslips (
  id INT PRIMARY KEY IDENTITY(1,1),
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  period_year INT NOT NULL,
  period_month INT NOT NULL,
  basic_salary DECIMAL(15,2),
  allowances DECIMAL(15,2),
  deductions DECIMAL(15,2),
  net_salary DECIMAL(15,2),
  file_path NVARCHAR(500), -- path to PDF/image
  json_data NVARCHAR(MAX), -- JSON breakdown (alternative to PDF)
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE()
);
```

---

## 5. Development Tools & Environment

### 5.1 Installation Prerequisites

**Already installed on system:**
- Node.js v24.14 ✓
- npm 11.11.0 ✓
- Git 2.53.0 ✓

**To install:**
```bash
npm install -g @ionic/cli
npm install -g typescript
npm install -g @angular/cli (optional, Ionic CLI includes it)
```

### 5.2 Project Setup

```bash
# Create Ionic + Angular project
ionic start hr-mobile-ionic angular

# Navigate into project
cd hr-mobile-ionic

# Serve locally (browser, fastest for UI dev)
ionic serve

# Build for production
ionic build --prod

# Add Android/iOS platforms (phase 2 — need Android Studio setup)
ionic capacitor add android
ionic capacitor add ios

# Build APK (need Android Studio)
ionic capacitor build android --prod

# Run on emulator or device
ionic capacitor run android
ionic capacitor run ios
```

### 5.3 Environment Configuration

**`.env` file (frontend, phase 2):**
```
IONIC_ENV=development
API_BASE_URL=http://localhost:3000
API_TIMEOUT=30000
LOG_LEVEL=debug
```

**`.env` file (backend, phase 2):**
```
NODE_ENV=development
PORT=3000
DB_SERVER=your-sql-server
DB_PORT=1433
DB_USER=sa
DB_PASSWORD=***
DB_NAME=hr_app
JWT_SECRET=your-secret-key
JWT_EXPIRY=7d
ENCRYPT=true
TRUST_SERVER_CERTIFICATE=false
```

**Login flow (backend):**
```
POST /api/auth/login
{
  "nip": "1234",
  "password": "280826"  // ddmmyy format
}
Backend validates:
1. Find employee by NIP
2. Verify password against bcrypt hash of (password from request)
3. Return JWT token with { nip, role, manager_id, department_id, exp }
```

### 5.4 Code Editors & IDEs

**Recommended:**
- **VS Code** (lightweight, extensions for Ionic/Angular/TypeScript)
- **WebStorm** (full IDE, excellent Angular support, paid)

**VS Code extensions:**
- Ionic extension
- Angular Language Service
- TypeScript Vue Plugin
- ES7+ React/Redux/React-Native snippets
- Prettier (code formatter)
- ESLint

---

## 6. Build & Deployment

### 6.1 Development Build
```bash
ionic serve
```
- Runs on `http://localhost:8100`
- Hot reload on file changes
- No native compilation needed

### 6.2 Production Build (Web)
```bash
ionic build --prod
```
- Output: `www/` folder
- Deploy to static hosting (GitHub Pages, Azure Static Web Apps, nginx, etc.)

### 6.3 Native Build (Android APK)

**Prerequisites:**
- Android Studio installed
- Android SDK tools
- Java JDK

```bash
ionic capacitor build android --prod
# OR
ionic capacitor build android --prod --release
```

Output: `android/app/build/outputs/apk/release/app-release.apk`

**Signing for Play Store (phase 3):**
- Create keystore file
- Sign APK with certificate

### 6.4 Native Build (iOS IPA)

**Prerequisites (macOS only):**
- Xcode 15+
- CocoaPods

```bash
ionic capacitor build ios --prod
```

Output: `.ipa` file for TestFlight / App Store

### 6.5 CI/CD Pipeline (Phase 3)

**Option 1: GitHub Actions**
```yaml
name: Build & Deploy
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '24.14'
      - run: npm install -g @ionic/cli
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: ionic build --prod
      - uses: actions/upload-artifact@v2
        with:
          name: build
          path: www/
```

**Option 2: Azure DevOps**
- Trigger on PR/push
- Build, test, generate APK/IPA
- Deploy to Azure Static Web Apps (web) + Play Store/App Store (mobile)

---

## 7. Testing Strategy

### 7.1 Unit Tests (Phase 2)
| Tool | Purpose |
|------|---------|
| `jasmine` (built-in) | Test framework |
| `karma` (built-in) | Test runner |

```bash
ng test
```

**Test files:** `*.spec.ts` alongside component files

### 7.2 E2E Tests (Phase 3)
| Tool | Purpose |
|------|---------|
| `cypress` or `playwright` | Browser automation |

```bash
ng e2e
```

### 7.3 Backend Tests (Phase 2)
| Tool | Purpose |
|------|---------|
| `jest` | Unit test framework |
| `supertest` | HTTP testing |

---

## 8. Dependencies & Package Versions

### 8.1 Frontend `package.json` (Phase 1)

```json
{
  "dependencies": {
    "@angular/animations": "^17.0.0",
    "@angular/common": "^17.0.0",
    "@angular/compiler": "^17.0.0",
    "@angular/core": "^17.0.0",
    "@angular/forms": "^17.0.0",
    "@angular/platform-browser": "^17.0.0",
    "@angular/platform-browser-dynamic": "^17.0.0",
    "@angular/router": "^17.0.0",
    "@capacitor/app": "^6.0.0",
    "@capacitor/core": "^6.0.0",
    "@capacitor/filesystem": "^6.0.0",
    "@capacitor/haptics": "^6.0.0",
    "@capacitor/keyboard": "^6.0.0",
    "@capacitor/status-bar": "^6.0.0",
    "@ionic/angular": "^8.0.0",
    "date-fns": "^3.0.0",
    "ionicons": "^7.2.0",
    "rxjs": "^7.8.0",
    "tslib": "^2.6.0",
    "zone.js": "^0.14.0"
  },
  "devDependencies": {
    "@angular-eslint/builder": "^17.0.0",
    "@angular-eslint/eslint-plugin": "^17.0.0",
    "@angular-eslint/eslint-plugin-template": "^17.0.0",
    "@angular-eslint/schematics": "^17.0.0",
    "@angular-eslint/template-parser": "^17.0.0",
    "@angular/cli": "^17.0.0",
    "@angular/compiler-cli": "^17.0.0",
    "@ionic/cli": "^8.0.0",
    "@types/jasmine": "~5.1.0",
    "@types/node": "^20.0.0",
    "jasmine-core": "~5.1.0",
    "karma": "~6.4.0",
    "karma-chrome-launcher": "~3.2.0",
    "karma-coverage": "~2.2.0",
    "karma-jasmine": "~5.1.0",
    "karma-jasmine-html-reporter": "~2.1.0",
    "typescript": "~5.2.0"
  }
}
```

### 8.2 Backend `package.json` (Phase 2 — Template)

```json
{
  "dependencies": {
    "express": "^4.18.0",
    "mssql": "^10.0.0",
    "jsonwebtoken": "^9.0.0",
    "bcryptjs": "^2.4.0",
    "dotenv": "^16.0.0",
    "cors": "^2.8.0",
    "joi": "^17.0.0",
    "morgan": "^1.10.0"
  },
  "devDependencies": {
    "typescript": "^5.2.0",
    "ts-node": "^10.0.0",
    "nodemon": "^3.0.0",
    "jest": "^29.0.0",
    "supertest": "^6.3.0"
  }
}
```

---

## 9. Security Checklist

### Frontend
- ✓ No hardcoded API keys / secrets
- ✓ HTTPS only in production
- ✓ Input validation on all forms
- ✓ XSS protection (Angular does by default)
- ✓ CSRF token handling (phase 2)

### Backend
- ✓ Password hashing with bcrypt (never plaintext)
- ✓ JWT token validation
- ✓ SQL injection prevention (parameterized queries via mssql driver)
- ✓ CORS configured (whitelist origins)
- ✓ Rate limiting (phase 2 or 3)
- ✓ Request validation (Joi middleware)
- ✓ Error handling (no stack traces in production)

### Database
- ✓ User permission per role (SQL Server GRANT)
- ✓ Encryption at rest (SQL Server TDE — optional phase 3)
- ✓ Backup strategy (daily incremental)
- ✓ Audit logging (who changed what, when)

---

## 10. Folder Structure (Recommended)

```
hr-mobile-ionic/
├── src/
│   ├── app/
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   │   ├── login.page.ts
│   │   │   │   ├── login.page.html
│   │   │   │   └── login.page.scss
│   │   │   └── auth.guard.ts
│   │   ├── home/
│   │   │   ├── home.page.ts
│   │   │   ├── home.page.html
│   │   │   └── home.page.scss
│   │   ├── leave/
│   │   │   ├── apply/
│   │   │   ├── history/
│   │   │   └── approval/
│   │   ├── payslip/
│   │   ├── purchase-request/
│   │   ├── purchase-order/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.scss
│   │   └── app-routing.module.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── leave.service.ts
│   │   ├── payslip.service.ts
│   │   ├── purchase.service.ts
│   │   ├── mock-data.service.ts
│   │   └── http-interceptor.service.ts
│   ├── models/
│   │   ├── user.model.ts
│   │   ├── leave-request.model.ts
│   │   ├── payslip.model.ts
│   │   ├── purchase-request.model.ts
│   │   └── purchase-order.model.ts
│   ├── shared/
│   │   ├── components/
│   │   ├── pipes/
│   │   └── validators/
│   ├── theme/
│   │   ├── variables.scss
│   │   └── global.scss
│   ├── environment/
│   │   ├── environment.ts (development)
│   │   └── environment.prod.ts (production)
│   ├── main.ts
│   ├── polyfills.ts
│   └── styles.scss
├── .env.example
├── .gitignore
├── ionic.config.json
├── angular.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.spec.json
├── karma.conf.js
├── package.json
├── package-lock.json
└── README.md

backend/ (Phase 2)
├── src/
│   ├── server.ts
│   ├── db.ts
│   ├── auth.ts
│   ├── routes/
│   │   ├── auth.routes.ts
│   │   ├── leave.routes.ts
│   │   ├── payslip.routes.ts
│   │   ├── purchase-request.routes.ts
│   │   └── purchase-order.routes.ts
│   ├── middleware/
│   │   ├── verify-token.ts
│   │   ├── require-role.ts
│   │   └── error-handler.ts
│   ├── models/
│   ├── validators/
│   └── utils/
├── schema/
│   └── schema.sql
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

---

## 11. Deployment Targets

| Target | Type | Phase | Notes |
|--------|------|-------|-------|
| **Web (PWA)** | Responsive web app | 1 | Deploy to GitHub Pages / Azure Static Web Apps / nginx |
| **Android (APK)** | Native mobile | 2 | Publish to Google Play Store |
| **iOS (IPA)** | Native mobile | 2 | Publish to Apple App Store |

**Minimum device requirements:**
- Android 10+
- iOS 14+
- 50 MB disk space (app + data)
- 4G/LTE connection (for backend API)

---

## 12. Known Limitations & Future Improvements

### Current (Phase 1)
- No backend integration (mock data only)
- No offline sync
- No push notifications
- Single approval level (manager → admin)
- No export to PDF/Excel

### Phase 2 Target Improvements
- Backend API integration
- JWT authentication
- Real SQL Server data
- User management (admin panel)

### Phase 3+ Roadmap
- Offline-first sync
- Push notifications
- Multi-level approval workflow
- PDF/Excel export
- Analytics dashboard
- Biometric login
- Dark mode

---

## 13. Contact & Support

- **Frontend lead:** (To be assigned)
- **Backend lead:** (To be assigned)
- **DB admin:** (To be assigned)
- **Slack channel:** #hr-app-dev
- **Repository:** (To be created on GitHub / Azure DevOps)

---

**Last Updated:** 2026-08-28  
**Next Review:** After Phase 1 completion (Sept 2026)
