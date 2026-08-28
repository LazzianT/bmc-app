# Development Guide — HR & Purchasing Mobile App

**Panduan setup environment dan workflow development untuk Ionic + Angular project.**

---

## 📋 Prerequisites

- **Windows 10/11** (atau macOS/Linux untuk iOS dev)
- **Node.js** v24.15.0+ (⚠️ upgrade dari v24.14.1)
- **npm** v11+ (installed)
- **Ionic CLI** v7.x (installed)
- **Git** v2.30+ (installed)
- **Android SDK** tools
- **Android Studio** (optional tapi recommended untuk build APK)
- **USB Debugging aktif** di HP Android
- **Kabel USB** untuk koneksi HP ke PC

---

## 🔧 Step 1: Update Node.js

### Method 1: Download Installer (Recommended)

1. **Buka:** https://nodejs.org/download
2. **Download:** `node-v24.15.0-x64.msi` (Windows 64-bit) atau versi terbaru LTS
3. **Jalankan installer (.msi):**
   - Klik Next sampai selesai
   - Pilih "Automatically install the necessary tools..." (optional)
4. **Restart terminal/PowerShell**
5. **Verifikasi:**
   ```bash
   node --version      # harus v24.15.0 atau lebih baru
   npm --version       # harus v11 atau lebih baru
   ```

### Method 2: Pakai NVM-Windows (Version Manager)

1. **Download:** https://github.com/coreybutler/nvm-windows/releases
2. **Install:** `nvm-setup.exe` (administrator mode)
3. **Install Node.js via nvm:**
   ```bash
   nvm install 24.15.0
   nvm use 24.15.0
   node --version      # verifikasi
   ```

---

## 🔧 Step 2: Verify Ionic CLI

```bash
npm list -g @ionic/cli
# Output: @ionic/cli@7.2.1 (atau versi 7.x lebih baru)
```

Jika belum terpasang:
```bash
npm install -g @ionic/cli
```

---

## 🔧 Step 3: Setup Android SDK Tools

### Option A: Via Android Studio (GUI — Recommended)

1. **Download & Install Android Studio:** https://developer.android.com/studio
2. **Jalankan Android Studio:**
   - Welcome → Next → Custom → Next
   - Di "SDK Components Setup":
     - ✅ Android SDK (Platform 34 atau terbaru)
     - ✅ Android SDK Platform-Tools (untuk `adb`)
     - ✅ Android Emulator (opsional — tidak dipakai Phase 1)
     - ✅ Android SDK Build-Tools (34.0.0)
   - Finish (tunggu download ~5-10 GB)

3. **Tambah PATH** (untuk `adb` accessible dari terminal):
   - Windows Search → "Environment Variables" → Edit → New
   - Variable name: `ANDROID_HOME`
   - Variable value: `C:\Users\[username]\AppData\Local\Android\Sdk` (atau path instalasi Android Studio)
   - OK → OK
   - **Restart terminal**

4. **Verifikasi:**
   ```bash
   adb version
   # Output: Android Debug Bridge version 1.0.x
   
   adb devices
   # Output: List of attached devices
   ```

### Option B: Command Line Only (Advanced)

```bash
# Install via npm (opsional alternative)
npm install -g @ionic/cli

# Atau manual setup platform-tools
# (Lebih kompleks — recommend Option A)
```

---

## 🔧 Step 4: Clone Project & Install Dependencies

```bash
# Navigate ke project root
cd C:\Users\falah\hr-mobile

# Jika belum ada git repo, initialize
git init
git config user.name "Your Name"
git config user.email "your@email.com"

# Jika sudah ada remote, clone
git clone [repo-url]

# Navigate ke mobile app folder
cd app-mobile

# Install npm dependencies
npm install
# (akan install @ionic/angular, @angular/*, rxjs, dll dari package.json)

# Verifikasi install
npm list | head -20
```

---

## ▶️ Step 5: Jalankan Development Server

### Option A: Browser Development (Fastest — Recommended Phase 1)

```bash
cd C:\Users\falah\hr-mobile\app-mobile

# Start Ionic dev server
npm start
# atau
ionic serve

# Output:
# > ng serve
# ✔ Compiled successfully.
# → Local: http://localhost:4200
# → Browser: Open automatically
```

**Buka di browser:**
- Desktop: `http://localhost:4200`
- HP (same WiFi): `http://[local-ip]:8100`
  - Cari local IP PC Anda: `ipconfig` → IPv4 Address
  - Contoh: `http://192.168.1.100:8100`

**Hot reload aktif:** Setiap kali save file → browser auto-refresh

---

### Option B: HP Android via USB (Real Device Testing)

**Prasyarat:**
- USB Debugging aktif di HP
- Kabel USB terhubung
- `adb devices` sudah mendeteksi HP

**Jalankan:**
```bash
cd C:\Users\falah\hr-mobile\app-mobile

# Build untuk Capacitor
npm run build

# Sync ke Android
npx cap copy android

# Buka di Android Studio (opsional — untuk debug native)
npx cap open android

# Atau jalankan langsung (perlu Gradle & JDK)
ionic capacitor run android
# (akan compile + install APK + run di HP)

# Alternative — pakai dev server + HP browser
npm start
# Di HP: buka Chrome → http://[local-ip]:8100
```

---

## 📱 Testing di HP via Local IP

**Setup (first time only):**

1. **Cari local IP PC Anda:**
   ```bash
   ipconfig
   # Cari "IPv4 Address" — contoh: 192.168.1.100
   ```

2. **Verifikasi HP & PC same network:**
   - PC: WiFi → [Network Name]
   - HP: WiFi → [Same Network Name]

3. **Start dev server:**
   ```bash
   npm start
   ```

4. **Di HP, buka Chrome:**
   - Address bar → `http://192.168.1.100:8100`
   - Tekan Enter
   - App load di HP

5. **Test workflow:**
   - Klik "Demo: Employee (1001)" button
   - Login → Home page
   - Test navigasi, form input, mock data

**Tips:**
- Jangan tutup terminal PC (dev server must run)
- Jika auto-refresh tidak jalan → refresh manual di HP (swipe down)
- Hot reload akan auto-refresh HP saat edit code

---

## 🏗️ Build Commands

### Development Build
```bash
npm start
# Atau
ionic serve
# Jalankan dev server di localhost:4200
```

### Production Build (Web)
```bash
npm run build
# Output: www/ folder (optimized production build)
```

### Build untuk Android APK (via Capacitor)
```bash
# 1. Build production
npm run build

# 2. Sync ke Capacitor
npx cap copy android

# 3A. Buka di Android Studio (recommended)
npx cap open android
# Di Android Studio: Build → Generate Signed Bundle/APK

# 3B. Atau build langsung
ionic capacitor build android --prod
# Output: android/app/build/outputs/apk/release/app-release.apk
```

### Run di Emulator Android (jika sudah setup)
```bash
ionic capacitor run android
# Pilih emulator atau device
```

---

## 🧪 Testing Commands

### Run Unit Tests
```bash
npm test
# Jalankan Karma test runner (Jest/Jasmine)
# Tekan 'a' untuk run all tests
```

### Run Linter
```bash
npm run lint
# Check code style, best practices
```

### Run All QA
```bash
npm run build
npm test
npm run lint
# Build + test + lint dalam satu command
```

---

## 📂 Folder Structure (Reference)

```
app-mobile/
├── src/
│   ├── app/
│   │   ├── auth/                    # Authentication module
│   │   │   ├── login/               # Login page
│   │   │   ├── auth.guard.ts        # Route protection
│   │   │   ├── auth.service.ts      # Auth logic
│   │   │   └── auth.module.ts
│   │   │
│   │   ├── home/                    # Home dashboard
│   │   ├── leave/                   # Leave module
│   │   │   ├── apply/
│   │   │   ├── history/
│   │   │   └── approval/
│   │   │
│   │   ├── payslip/                 # Payslip module
│   │   ├── purchase-request/        # PR module
│   │   ├── purchase-order/          # PO module
│   │   │
│   │   ├── shared/                  # Reusable components
│   │   │   ├── components/
│   │   │   ├── pipes/
│   │   │   └── validators/
│   │   │
│   │   ├── models/                  # TypeScript interfaces
│   │   │   ├── user.model.ts
│   │   │   ├── leave.model.ts
│   │   │   ├── purchase.model.ts
│   │   │   └── payslip.model.ts
│   │   │
│   │   ├── services/                # Business logic
│   │   │   ├── auth.service.ts
│   │   │   ├── mock-data.service.ts # Phase 1: mock data
│   │   │   ├── leave.service.ts
│   │   │   ├── payslip.service.ts
│   │   │   └── purchase.service.ts
│   │   │
│   │   ├── app.module.ts
│   │   ├── app-routing.module.ts
│   │   └── app.component.*
│   │
│   ├── assets/                      # Images, icons, fonts
│   ├── theme/
│   │   └── variables.scss           # Ionic color variables
│   ├── global.scss                  # Global styles
│   ├── index.html
│   ├── main.ts
│   └── styles.scss
│
├── android/                         # Capacitor Android build output
├── ios/                            # Capacitor iOS build output (macOS only)
├── www/                            # Production build output
├── node_modules/                   # npm packages
├── capacitor.config.ts
├── angular.json                    # Angular CLI config
├── tsconfig.json                   # TypeScript config
├── package.json                    # npm packages definition
├── ionic.config.json               # Ionic config
└── README.md
```

---

## 🔍 Debugging

### Browser DevTools
```bash
npm start
# Di browser: F12 (atau Ctrl+Shift+I)
# → Console tab untuk error messages
# → Network tab untuk API calls
# → Application tab untuk localStorage
```

### Ionic DevTools Extension
1. Chrome Web Store → Search "Ionic DevTools"
2. Install extension
3. Buka DevTools → Ionic tab
4. Lihat Ionic events, page transitions, dll

### HP via USB (Chrome Remote Debugging)
```bash
# 1. HP via USB, USB Debugging ON
adb devices    # verifikasi terhubung

# 2. Di PC Chrome
# chrome://inspect

# 3. Pilih device dari list
# Klik "Inspect" → Remote DevTools
```

### Android Studio Debugging
```bash
npx cap open android
# Di Android Studio: Run → Debug 'app'
# Set breakpoints, step through code
```

---

## 🚀 Git Workflow

### Initialize Repo (first time)
```bash
cd C:\Users\falah\hr-mobile
git init
git config user.name "Your Name"
git config user.email "your@email.com"
git add .
git commit -m "Initial commit - project structure & documentation"
git remote add origin https://github.com/yourusername/hr-mobile.git
git push -u origin main
```

### Daily Development
```bash
# 1. Pull latest
git pull origin main

# 2. Create feature branch
git checkout -b feature/login-page

# 3. Make changes, test

# 4. Stage & commit
git add src/app/auth/login/
git commit -m "feat: implement login page with validation"

# 5. Push
git push origin feature/login-page

# 6. Create Pull Request on GitHub
# (atau git push → open GitHub → PR UI)
```

### Merge to Main
```bash
# Code review → approve → merge
# (via GitHub PR UI atau CLI)

git checkout main
git pull origin main
```

---

## ⚠️ Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| `ng: command not found` | Install Angular CLI: `npm install -g @angular/cli` |
| `adb: command not found` | Setup Android SDK PATH (see Step 3 above) |
| `npm ERR! code ERESOLVE` | Delete node_modules + package-lock.json, `npm install` ulang |
| Port 4200 already in use | Kill process: `lsof -i :4200` (macOS/Linux) atau `netstat -ano` (Windows) |
| HP tidak terdeteksi `adb devices` | Restart USB, enable USB Debugging, install USB drivers |
| Hot reload tidak jalan | Save file kembali, atau refresh manual di browser |
| Build error `Cannot find module` | `npm install` ulang, atau `npm update` |
| HTTPS certificate error | Phase 2 — backend akan pakai HTTPS signing |

---

## 📞 Support & Resources

### Documentation
- **PRD.md** — Feature specification
- **TECHSTACK.md** — Technology details
- **API_CONTRACT.md** — Backend API endpoints
- **Ionic Docs:** https://ionicframework.com/docs
- **Angular Docs:** https://angular.io/docs
- **Capacitor Docs:** https://capacitorjs.com/docs

### Team Communication
- **Slack:** #hr-app-dev
- **GitHub Issues:** For bugs & feature requests
- **Pull Request Reviews:** Peer review before merge

---

## 📅 Next Steps

1. ✅ Update Node.js to v24.15.0+
2. ✅ Verify Ionic CLI & Android SDK
3. ✅ Clone project & `npm install`
4. ✅ Run `npm start` → test di browser
5. ✅ Test di HP via local IP
6. ✅ Create first feature branch & push

---

**Last Updated:** 2026-08-28  
**For questions:** See #hr-app-dev Slack or create GitHub issue
