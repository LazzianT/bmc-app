# HR & Purchasing Mobile Application

**Aplikasi mobile internal perusahaan untuk manajemen pengajuan cuti, izin, Purchase Request, Purchase Order, dan slip gaji.**

## 🎯 Tujuan

Centralize HR requests (cuti, izin, PR, PO) dalam satu aplikasi mobile yang mudah digunakan, mempercepat approval workflow, dan memberikan akses instan ke slip gaji karyawan.

## 📱 Platform & Teknologi

- **Platform:** Android (prioritas), iOS (roadmap)
- **Framework:** Ionic + Angular + Capacitor
- **Backend:** Node.js (Express) + SQL Server (on-premise)
- **Auth:** NIP (4-digit) + Password (DOB format ddmmyy)

## ✨ Fitur Utama

### 1. Authentication
- Login dengan NIP (4 digit) + Password (tanggal lahir format ddmmyy)
- Role-based access control (Employee / Manager / Admin)
- Session timeout 30 menit inaktif
- Auto-logout

### 2. Cuti & Izin (Leave)
- **Employee:** Ajukan cuti/izin, lihat riwayat, cek status approval
- **Manager:** Approve/reject pengajuan dari subordinate (direct report)
- **Admin:** View-only, lihat semua request
- Tipe: Cuti Tahunan, Izin Pribadi, Sakit, Cuti Darurat
- Durasi: Hitung otomatis working days
- Status timeline: Pending → Approved/Rejected

### 3. Purchase Request (PR)
- **Employee/Manager:** Submit PR (item, qty, cost, kategori, alasan bisnis)
- **Manager:** Approve/reject PR dari subordinate
- **Approval to PO:** Manager bisa langsung buat PO dari PR approved
- Status: Pending → Approved → PO Created / Rejected

### 4. Purchase Order (PO)
- **Manager:** Buat PO dari PR approved (auto-fill dari PR data)
- **Workflow:** Draft → Pending Approval → Approved → Sent → Delivered
- Vendor selection dari existing list atau input baru
- Auto-generate PO number (PO-YYYY-MM-XXXXX)

### 5. Slip Gaji (Payslip)
- **Employee:** Cek slip gaji milik sendiri (read-only)
- **Manager:** View slip gaji team (opsional Phase 1)
- **Admin:** Full access
- Breakdown: Basic salary, allowances, deductions, net salary
- Download/print tersedia (Phase 2)

### 6. Dashboard / Home
- Employee view: Pending requests, recent approvals, upcoming payslip
- Manager view: Pending approvals count, team requests summary
- Admin view: System stats, total users, request breakdown by status

## 👥 Roles & Permissions

| Role | Fitur |
|------|-------|
| **Employee** | Ajukan cuti/izin/PR, lihat riwayat milik sendiri, cek slip gaji (self), NOT approve |
| **Manager** | Create requests + approve subordinate requests (1-level) + NOT admin re-approval |
| **Admin** | View all (read-only), user management, system config, NOT approve/reject |

## 🔐 Approval Workflow

**1-Level Only (Manager Approval Final):**
```
Employee Submit → Manager Approve/Reject (FINAL)
                ↘ Admin observes (read-only, no re-approval)
```

**Department Hierarchy:**
- Tree structure: parent_department_id
- Employee manager_id = direct manager (head/supervisor)
- Approval hanya oleh direct manager, tidak ada multi-level chain

## 🔑 Key Business Rules

### Cuti & Izin
- Start date ≥ hari ini (tidak bisa submit cuti waktu lalu)
- End date ≥ start date
- Duration > 0 working days
- Reason mandatory (min 10 chars)
- Cuti Tahunan max 12 hari per tahun (enforcement Phase 2)

### Purchase Request
- Semua field wajib (description, qty, cost, category, reason)
- Qty ≥ 1
- Cost validation (positive, reasonable max Rp 100juta)
- Attachment optional (proof, spec sheet)

### Purchase Order
- Hanya bisa dibuat dari PR dengan status "Approved"
- Total amount flexible (dari PR estimate, bisa disesuaikan)
- Delivery date ≥ hari ini
- Vendor dari list existing atau input baru

### Payslip
- Employee hanya lihat slip gaji sendiri
- Manager bisa lihat slip gaji subordinate (optional Phase 1)
- Admin full access
- Download/print Phase 2

## 🎨 User Interface Overview

### Authentication Screen
- NIP input (4 digit)
- Password input (masked, ddmmyy format)
- Demo buttons (testing only, remove Phase 2)
- Error messages per field
- Remember me (optional Phase 2)

### Home Dashboard (Role-based)
- Header: User greeting, logout button
- Quick stats: Pending requests, recent approvals
- Menu shortcuts: Apply Leave, View Payslip, My Requests, Approvals
- Notification card: Status updates

### Leave Module
- Apply form: Type, start/end date picker, duration (auto-calc), reason textarea
- History list: Filterable by type/status/date, detail modal per item
- Approval list (manager): Pending only, approve/reject with reason input
- Status badge color-coded: Pending (yellow), Approved (green), Rejected (red)

### Purchase Module (similar to Leave)
- Apply form: Item desc, qty, cost (Rp format), category dropdown, reason
- History list: Filter by category/status/date
- Approval list (manager): Pending PR, approve/reject, create PO direct

### Payslip Module
- List: Filter by period (month/year)
- Detail: Summary (basic, allowances, deductions, net) + breakdown collapsible
- Download button (Phase 2)

## 📊 Non-Functional Requirements

### Security & Privacy
- HTTPS only in production
- JWT token (7-day expiry)
- Password hashed via bcrypt (never plaintext)
- Role-based access enforced at UI + backend
- PII (salary, DOB) encrypted, only self + authorized manager/admin
- Session timeout 30 min inactivity → auto-logout
- No hardcoded secrets (env variables)

### Performance
- Page load < 2 sec (mock data Phase 1)
- List handle 500+ items (pagination/virtualization)
- API response < 1 sec (Phase 2)
- Mobile-optimized (battery, data usage)

### Usability & Accessibility
- WCAG 2.1 AA compliance (buttons, contrast, alt text, screen reader)
- Responsive: portrait mobile, landscape, tablet, desktop web
- Error messages clear, no jargon
- Consistent UI across pages
- Indonesian language primary, English optional (Phase 2)

### Reliability
- 99% uptime target (Phase 2+)
- Daily backups (infrastructure team)
- Graceful error handling (network, timeout, server errors)
- Offline graceful degradation (Phase 2)

## 📅 Development Roadmap

### Phase 1: UI/Frontend (Aug-Sep 2026)
- ✓ Project setup (Ionic + Angular)
- ✓ Models & mock service
- ✓ Login page + auth guard
- ⏳ Home dashboard
- ⏳ Leave module (apply, history, approval)
- ⏳ Payslip module
- ⏳ Purchase Request/Order module
- ⏳ Shared components & styling
- ⏳ Responsive design testing
- **Deliverable:** APK/web app functional UI, mock data workflow

### Phase 2: Backend Integration (Sep-Oct 2026)
- Express API setup
- SQL Server schema + seeding
- Auth endpoint
- CRUD endpoints (leave, PR, PO, payslip)
- JWT middleware
- Connect mobile app to real API
- **Deliverable:** End-to-end workflows with real database

### Phase 3: Testing & Deployment (Oct-Nov 2026)
- Unit tests (frontend + backend)
- Integration tests
- UAT with stakeholders
- Security audit
- Build APK for Play Store
- Host web admin panel (optional)
- **Deliverable:** Production-ready app

### Phase 4: Post-Launch (Nov 2026+)
- Monitor bugs & performance
- Collect user feedback
- Phase 2 features (push notif, export PDF, advanced analytics)

## ✅ Definition of Done

**Phase 1 Complete:**
- All UI pages render correctly
- Mock data flows work end-to-end
- Responsive design tested (mobile, tablet, desktop)
- Login/logout + auth guard verified
- Form validations working
- Error messages displaying
- No console errors/warnings

**Phase 2 Complete:**
- All API endpoints tested
- Real data from SQL Server flowing
- CRUD operations working (create, read, update, delete)
- Auth token valid & refreshing
- Role-based access enforced
- No hardcoded credentials

**Phase 3 Complete:**
- Test coverage ≥ 80%
- Zero critical security vulnerabilities
- Performance metrics met (< 2sec load)
- UAT sign-off from stakeholders
- Deployment to Play Store

## 🎓 Success Metrics

| Metric | Target | Phase |
|--------|--------|-------|
| Adoption rate | 80% dalam 3 bulan | Phase 3 |
| Approval turnaround | 24 jam rata-rata | Phase 3 (real use) |
| Page load time | < 2 sec | Phase 1 |
| Uptime | 99% | Phase 2+ |
| Test coverage | ≥ 80% | Phase 3 |
| Security audit | 0 critical vulns | Phase 3 |

## 📋 Glossary

- **NIP** — Nomor Induk Pegawai (4-digit employee number)
- **Cuti Tahunan** — Annual paid leave
- **Izin Pribadi** — Personal unpaid leave
- **PR (Purchase Request)** — Employee request untuk beli item/service
- **PO (Purchase Order)** — Formal order ke vendor setelah PR approved
- **Slip Gaji** — Monthly payslip dengan salary breakdown
- **RBAC** — Role-Based Access Control
- **JWT** — JSON Web Token (stateless auth)
- **Capacitor** — Framework untuk build native Android/iOS dari web code

## 📚 References

- Lihat `TECHSTACK.md` untuk teknologi detail
- Lihat `API_CONTRACT.md` untuk endpoint specification
- Lihat `DATABASE_SCHEMA.md` untuk DB design
- Lihat `DEVELOPMENT_GUIDE.md` untuk setup dev environment

---

**Document Owner:** Development Team  
**Last Updated:** 2026-08-28  
**Status:** Planning Phase Complete — Ready for Implementation
