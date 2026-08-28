# Plan Pengembangan — HR & Purchasing Mobile App

**Ionic + Angular + Capacitor | Node.js + Express | SQL Server**

---

## 📅 Timeline & Phases

### Phase 1: UI/Frontend Development (2-3 minggu)
**Tujuan:** Semua halaman UI functional dengan mock data, siap untuk review

| Week | Tasks | Deliverable |
|------|-------|-------------|
| W1 | Setup Ionic project, scaffold pages, mock service | Project structure ready |
| W2 | Login page, Home dashboard, Leave module (apply+history+approval) | Auth flow + Leave complete |
| W3 | Payslip, Purchase Request/Order modules, shared components | All pages UI complete |
| W4 (optional) | Styling, responsive design, accessibility check | Polish & test |

**Estimated:** 15-20 dev days (1 person)

### Phase 2: Backend Integration (2-3 minggu)
**Tujuan:** Backend API complete, connect ke mobile app, real data flowing

| Week | Tasks | Deliverable |
|------|-------|-------------|
| W1 | Express setup, database schema, connection string | Backend scaffold |
| W2 | Auth + CRUD endpoints (leave, PR, PO, payslip) | API endpoints complete |
| W3 | Frontend integration, testing, bug fixes | End-to-end workflows |

**Estimated:** 15-20 dev days (1 person backend + 1 frontend integration)

### Phase 3: Testing & Deployment (1-2 minggu)
**Tujuan:** App production-ready, tested, signed, published to Play Store

| Week | Tasks | Deliverable |
|------|-------|-------------|
| W1 | Unit tests, integration tests, UAT with stakeholders | Test report |
| W2 | Security audit, build APK, Play Store preparation | Production APK |

**Estimated:** 10-15 days (1 QA + 1 dev)

### Phase 4: Post-Launch (Ongoing)
**Tujuan:** Monitor, maintain, collect feedback untuk Phase 2 features

---

## 🎯 Milestones

| Milestone | Date | Owner | Status |
|-----------|------|-------|--------|
| Documentation Complete | 2026-08-28 | Dev Team | ✅ In Progress |
| Dev Environment Setup | 2026-09-01 | Dev Lead | ⏳ Pending |
| Phase 1 UI Complete | 2026-09-15 | Frontend Dev | ⏳ Pending |
| Phase 1 UAT | 2026-09-20 | QA + PO | ⏳ Pending |
| Phase 2 Backend Done | 2026-10-05 | Backend Dev | ⏳ Pending |
| Phase 2 Integration | 2026-10-15 | Frontend + Backend | ⏳ Pending |
| Phase 3 Testing | 2026-10-25 | QA | ⏳ Pending |
| APK Ready for Production | 2026-11-01 | Dev + Release | ⏳ Pending |
| Play Store Launch | 2026-11-10 | Release Mgmt | ⏳ Pending |

---

## 📋 Phase 1: UI/Frontend Checklist

### Setup & Project Structure
- [ ] Node.js v24.15.0+ installed & verified
- [ ] Ionic CLI v7.x installed
- [ ] Android SDK tools installed (adb, platform-tools)
- [ ] Ionic blank project created (`ionic start app-mobile angular --capacitor`)
- [ ] Folder structure created (models, services, pages, shared components)
- [ ] Git initialized & pushed to GitHub

### Core Infrastructure
- [ ] Models defined (User, Leave, Purchase, Payslip)
- [ ] AuthService created (login mock, JWT token storage)
- [ ] MockDataService created (3 demo users, sample leave/PR/PO/payslip data)
- [ ] AuthGuard created (protect routes, role-based access)
- [ ] App routing configured (lazy loading per feature module)
- [ ] ReactiveFormsModule imported in app.module

### Pages to Create (12-15 pages)
- [ ] Login page (NIP + password input, demo buttons, validation)
- [ ] Home dashboard (Employee/Manager/Admin variants)
- [ ] Leave apply form
- [ ] Leave history list (filter, sort, detail modal)
- [ ] Leave approval list (manager only)
- [ ] Payslip list (filter by period)
- [ ] Payslip detail (breakdown view)
- [ ] Purchase Request apply form
- [ ] Purchase Request history
- [ ] Purchase Request approval (manager)
- [ ] Purchase Order apply form (pre-filled from PR)
- [ ] Purchase Order history
- [ ] Purchase Order approval (manager)
- [ ] Settings page (logout, profile)

### Shared Components (reusable UI)
- [ ] Header component (logo, user menu, logout)
- [ ] Status badge component (color-coded: pending/approved/rejected)
- [ ] List item component (requests, payslips)
- [ ] Empty state component
- [ ] Loading spinner component
- [ ] Modal/dialog for approval actions
- [ ] Toast notifications
- [ ] Error message display

### Form Validation & Utilities
- [ ] Custom validators (NIP format, date range, cost range)
- [ ] Pipes (date formatting, currency Rp format, status label)
- [ ] Error handling service (catch errors, show user-friendly messages)
- [ ] Local storage service (save auth token, user profile)

### Styling & Responsive Design
- [ ] Ionic theme variables customized (colors, spacing)
- [ ] SCSS/CSS for each page (mobile-first, then tablet, desktop)
- [ ] Responsive breakpoints tested (iPhone 12, iPad, desktop 1920px)
- [ ] Accessibility audit (WCAG 2.1 AA — contrast, labels, screen reader)
- [ ] Dark mode support (optional Phase 1)

### Testing & Validation
- [ ] Login flow tested with 3 demo users (employee/manager/admin)
- [ ] Navigation between pages verified (router working)
- [ ] Form validations tested (empty fields, pattern, length)
- [ ] Mock data flows end-to-end (submit → list update → detail view)
- [ ] Responsive design checked on multiple screen sizes
- [ ] Console errors/warnings cleared

### Documentation
- [ ] README.md in app-mobile/ (setup, run, build instructions)
- [ ] Component README (if complex)
- [ ] API contract doc (for Phase 2 backend team)

---

## 📋 Phase 2: Backend Integration Checklist

### Backend Setup (Express)
- [ ] Node.js + Express server initialized
- [ ] .env file created (DB credentials, JWT secret, PORT)
- [ ] CORS configured
- [ ] Morgan logging middleware
- [ ] Error handling middleware

### Database (SQL Server)
- [ ] Connection string configured & tested
- [ ] Migration scripts created (CREATE TABLE statements)
- [ ] Tables created: employees, departments, leave_requests, purchase_requests, purchase_orders, payslips
- [ ] Seed data inserted (3 demo users, 1 department hierarchy, sample requests)
- [ ] Indexes created for performance

### Authentication Endpoints
- [ ] `POST /api/auth/login` — validate NIP + password, return JWT + user
- [ ] `GET /api/auth/profile` — return current user from token
- [ ] `POST /api/auth/logout` — invalidate token (optional)
- [ ] JWT verification middleware
- [ ] Password hashing with bcryptjs
- [ ] Token refresh logic (optional)

### Leave Endpoints
- [ ] `GET /api/leave` — list own requests (employee) or all (admin)
- [ ] `POST /api/leave` — submit new leave request
- [ ] `GET /api/leave/:id` — get leave detail
- [ ] `PUT /api/leave/:id` — update (only own, status=pending)
- [ ] `DELETE /api/leave/:id` — cancel (only own, status=pending)
- [ ] `GET /api/leave/pending` — manager's pending approvals
- [ ] `PUT /api/leave/:id/approve` — manager approve
- [ ] `PUT /api/leave/:id/reject` — manager reject (with reason)
- [ ] Query filters: by type, status, date range

### Purchase Request Endpoints
- [ ] `GET /api/pr` — list own or all
- [ ] `POST /api/pr` — create new PR
- [ ] `GET /api/pr/:id` — detail
- [ ] `PUT /api/pr/:id` — update (owner, status=pending)
- [ ] `GET /api/pr/pending` — manager's pending
- [ ] `PUT /api/pr/:id/approve` — approve
- [ ] `PUT /api/pr/:id/reject` — reject
- [ ] `PUT /api/pr/:id/create-po` — create PO from approved PR

### Purchase Order Endpoints
- [ ] `GET /api/po` — list all
- [ ] `POST /api/po` — create from PR
- [ ] `GET /api/po/:id` — detail
- [ ] `PUT /api/po/:id/approve` — approve
- [ ] `PUT /api/po/:id/reject` — reject
- [ ] `PUT /api/po/:id/status` — update status (sent, delivered)
- [ ] `GET /api/po/pending` — manager's pending

### Payslip Endpoints
- [ ] `GET /api/payslip` — list (self for employee, all for admin)
- [ ] `GET /api/payslip/:id` — detail
- [ ] `GET /api/payslip/download/:id` — download PDF (Phase 2)

### Other Endpoints
- [ ] `GET /api/departments` — department tree (for UI dropdown)
- [ ] `GET /api/employees` — list employees (admin only)
- [ ] `POST /api/employees` — create employee (admin)
- [ ] `PUT /api/employees/:id` — update employee (admin)

### Frontend Integration
- [ ] Replace MockDataService → real HttpClient calls
- [ ] Add HTTP interceptor (add JWT to headers, handle 401/403)
- [ ] Error handling (show toast for network/server errors)
- [ ] Remove demo buttons from login page
- [ ] Test end-to-end: login → submit request → manager approve → status update

### Testing
- [ ] Postman/Insomnia collection created for all endpoints
- [ ] Manual API testing (happy path + error cases)
- [ ] Backend unit tests (Jest)
- [ ] Integration tests (real DB)

---

## 📋 Phase 3: Testing & Deployment Checklist

### Quality Assurance
- [ ] Test plan document created (test cases, scenarios)
- [ ] Login flow testing (3 roles)
- [ ] Leave workflow testing (submit → pending → approve/reject)
- [ ] Purchase workflow testing (PR → PO → approval)
- [ ] Payslip access testing (self only, manager, admin)
- [ ] Error scenarios tested (network offline, server error, invalid input)
- [ ] Responsive design verified (mobile, tablet, desktop)
- [ ] Accessibility audit (WCAG 2.1 AA)
- [ ] Performance testing (load time, API response time)
- [ ] Security testing (no hardcoded secrets, HTTPS in production)

### Unit & Integration Testing
- [ ] Frontend unit tests (services, guards, pipes) — Jest
- [ ] Backend unit tests (controllers, middleware) — Jest
- [ ] Integration tests (API + DB) — Supertest
- [ ] Test coverage report (target ≥ 80%)

### User Acceptance Testing (UAT)
- [ ] UAT environment setup (staging backend + DB)
- [ ] Stakeholder testing (HR, Finance, managers)
- [ ] UAT test cases document
- [ ] Bug tracking & fixes
- [ ] UAT sign-off from PO

### Security Audit
- [ ] OWASP Top 10 check
- [ ] No hardcoded credentials in code/config
- [ ] JWT validation working
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS protection (Angular auto-sanitizes)
- [ ] HTTPS enforced in production
- [ ] Secrets in .env (not .git)
- [ ] Security audit report

### Build & Signing
- [ ] Android keystore created (signing key for Play Store)
- [ ] APK signed with production key
- [ ] APK size optimized (< 50MB)
- [ ] Proguard rules configured (code obfuscation)
- [ ] Version number & build number set
- [ ] Changelog documented

### Play Store Preparation
- [ ] Google Play account created
- [ ] App listing created (description, screenshots, privacy policy)
- [ ] App icon & screenshots prepared
- [ ] Release notes written
- [ ] Country/region selection
- [ ] Content rating questionnaire
- [ ] Pricing set (free)

### Deployment
- [ ] APK uploaded to Play Store
- [ ] Internal testing phase (QA team)
- [ ] Closed beta phase (5-10 testers)
- [ ] Production release
- [ ] Backend in production (accessible from public)
- [ ] SSL certificate installed
- [ ] Database backups configured

---

## 🛠️ Tech Stack Verification

| Component | Version | Status | Notes |
|-----------|---------|--------|-------|
| Node.js | ≥24.15.0 | ⚠️ Update needed | Current: v24.14.1 |
| npm | ≥11 | ✅ | Installed: v11.11.0 |
| Ionic CLI | ≥7 | ✅ | Installed: v7.2.1 |
| Angular | 17.x | ✅ | Will scaffold with Ionic |
| TypeScript | 5.x | ✅ | Included in Ionic |
| Capacitor | 6.x | ✅ | Included in Ionic |
| Android SDK | 34.0.0+ | ⚠️ Check | May need install |
| Android Studio | latest | ❓ Optional | For APK build |
| Git | ≥2.30 | ✅ | Installed: v2.53.0 |
| SQL Server | on-premise | ⚠️ TBD | Credentials needed |

---

## 👥 Team & Roles

| Role | Person | Phase 1 | Phase 2 | Phase 3 |
|------|--------|---------|---------|---------|
| Frontend Lead | (TBD) | Lead | Support | Support |
| Backend Lead | (TBD) | — | Lead | Support |
| QA/Tester | (TBD) | Support | Support | Lead |
| Product Owner | (TBD) | Review | Review | UAT |
| DevOps/Release | (TBD) | — | — | Lead |

**Estimated team size:** 2-3 people (1 frontend, 1 backend, 1 QA)

---

## 📊 Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| Node.js version incompatibility | Medium | High | Update to v24.15.0+ early |
| SQL Server connection issues | Medium | High | Test connection string Phase 1 |
| Android SDK not installed | Low | Medium | Provide install guide, verify early |
| Scope creep (feature additions mid-phase) | High | High | Strict change control, roadmap Phase 2 |
| Performance issues on old devices | Medium | Medium | Test on low-end Android early |
| Security vulnerabilities in Phase 2 | Medium | High | Security audit before production |
| iOS not fully compatible Phase 1 | Low | Low | iOS roadmap Phase 4+ OK |

---

## 🚀 Success Criteria

- ✅ Phase 1: All UI pages render, mock data flows end-to-end, responsive design verified
- ✅ Phase 2: All API endpoints working, real data flowing, 0 critical bugs
- ✅ Phase 3: Test coverage ≥80%, security audit passed, APK signed and ready
- ✅ Launch: App live on Play Store, ≥80% adoption in first 3 months

---

**Last Updated:** 2026-08-28  
**Next Review:** After Phase 1 UAT (approx 2026-09-20)  
**Document Owner:** Development Team
