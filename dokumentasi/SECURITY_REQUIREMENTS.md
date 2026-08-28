# Security Requirements — HR & Purchasing Mobile App

**Authentication, Authorization, Data Protection, dan Security Best Practices**

---

## 🔐 Authentication Flow

### Login Process

**Step 1: Client Input**
```
User enters:
- NIP: 4-digit (e.g., "1001")
- Password: DOB format ddmmyy (e.g., "150595")
```

**Step 2: Client Validation**
```typescript
// Phase 1: Mock validation
- NIP format: ^[0-9]{4}$
- Password format: ^[0-9]{6}$ (ddmmyy)
- Both fields required
- Display client-side error messages if invalid
```

**Step 3: API Request (Phase 2)**
```
POST /api/auth/login
Content-Type: application/json

{
  "nip": "1001",
  "password": "150595"  // plaintext → server will hash & compare
}
```

**Step 4: Server Validation & Hashing (Phase 2)**
```
1. Find employee by NIP
2. Hash incoming password (bcrypt)
3. Compare with stored password_hash
4. If match:
   - Generate JWT token
   - Return { token, user }
5. If no match:
   - Return 401 Unauthorized
   - Log attempt (for audit)
```

**Step 5: Token Storage (Client)**
```typescript
// localStorage (Phase 1: mock token)
localStorage.setItem('authToken', jwt_token);
localStorage.setItem('currentUser', JSON.stringify(user));

// Phase 2: Use Capacitor Secure Storage (recommended for production)
import { Storage } from '@capacitor/storage';
await Storage.set({
  key: 'authToken',
  value: jwt_token
});
```

**Step 6: Session Management**
```
- Token expiry: 7 days (configurable)
- Session timeout: 30 minutes inactivity → auto-logout
- Logout: Clear localStorage + redirect to login
- Token refresh: Optional Phase 2 (refresh token endpoint)
```

---

## 👥 Role-Based Access Control (RBAC)

### Roles Definition

| Role | NIP Pattern | Permissions | Database `role` |
|------|-------------|-------------|-----------------|
| **Employee** | Any | Create own requests, view self, NOT approve | `'employee'` |
| **Manager** | Any | Create own + approve direct reports | `'manager'` |
| **Admin** | Any | View all (read-only), manage users, system config | `'admin'` |

### Access Matrix

| Feature | Employee | Manager | Admin |
|---------|----------|---------|-------|
| Apply Cuti/Izin | ✅ Own | ✅ Own | ✅ (Any) |
| View Riwayat | ✅ Own | ✅ Own + Team | ✅ All |
| Approve Cuti/Izin | ❌ | ✅ Subordinates | ❌ (View only) |
| Apply PR/PO | ✅ Own | ✅ Own | ✅ (Any) |
| Approve PR/PO | ❌ | ✅ Subordinates | ❌ (View only) |
| Lihat Slip Gaji | ✅ Own | ✅ Own + Team | ✅ All |
| Download Slip | ✅ Own | ✅ Own + Team | ✅ All |
| User Management | ❌ | ❌ | ✅ |
| System Settings | ❌ | ❌ | ✅ |

### Implementation (Frontend)

```typescript
// app.component.ts
export class AppComponent {
  constructor(private authService: AuthService) {}

  canAccess(feature: string, role: string): boolean {
    const permissions = {
      'employee': ['apply_leave', 'view_own_payslip'],
      'manager': ['apply_leave', 'approve_leave', 'view_team_payslip'],
      'admin': ['view_all', 'manage_users', 'system_config']
    };
    return permissions[role]?.includes(feature) || false;
  }
}

// in template
<button *ngIf="canAccess('approve_leave', currentUser.role)">
  Approve
</button>
```

### Implementation (Backend)

```typescript
// middleware/require-role.ts
export function requireRole(...roles: string[]) {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
}

// routes/leave.ts
router.put(
  '/leave/:id/approve',
  verifyToken,
  requireRole('manager', 'admin'),  // Only manager can approve
  approveLeaveController
);
```

### Approval Authorization (1-Level)

```typescript
// Backend: Manager can ONLY approve subordinates

async function approveLeave(req, res) {
  const leaveId = req.params.id;
  const managerId = req.user.id;
  
  // 1. Get leave request
  const leave = await LeaveRequest.findById(leaveId);
  
  // 2. Get employee who created the leave
  const employee = await Employee.findById(leave.employee_id);
  
  // 3. Verify manager is direct manager of employee
  if (employee.manager_id !== managerId) {
    return res.status(403).json({ error: 'Not authorized to approve this request' });
  }
  
  // 4. If authorized, approve
  leave.status = 'approved';
  leave.approved_by = managerId;
  leave.approval_date = new Date();
  await leave.save();
  
  res.json({ message: 'Approved', leave });
}
```

---

## 🔒 Data Protection

### Password Security

**Rules:**
- ✅ Always hash passwords (bcryptjs, not plaintext)
- ✅ Salt: bcrypt auto-generates (cost factor 10)
- ✅ Never log/display passwords
- ✅ HTTPS required (Phase 2+)

**Implementation:**
```typescript
// server.ts (Express backend)
import bcrypt from 'bcryptjs';

// Register / Set password
async function hashPassword(password: string): Promise<string> {
  const salt = await bcrypt.genSalt(10);
  return bcrypt.hash(password, salt);
}

// Login / Verify password
async function verifyPassword(inputPassword: string, hashedPassword: string): Promise<boolean> {
  return bcrypt.compare(inputPassword, hashedPassword);
}

// Store in DB
const passwordHash = await hashPassword(req.body.password);
await db.query(
  'UPDATE employees SET password_hash = ? WHERE nip = ?',
  [passwordHash, req.body.nip]
);
```

### Sensitive Data Storage

| Data | Storage | Encryption | Access |
|------|---------|-----------|--------|
| JWT Token | localStorage (Phase 1) / Secure Storage (Phase 2) | In transit: HTTPS | All logged-in users |
| User Profile | localStorage (Phase 1) | Encrypted at rest (Phase 2) | Own user |
| Payslip Data | SQL Server | DB encryption (optional Phase 3) | Self + manager + admin |
| Password Hash | SQL Server | bcrypt (one-way) | Backend only |
| Credentials | .env file | Not in .git (gitignore) | Server only |

### Secure Transmission (HTTPS)

**Phase 1 (Development):**
- ✅ HTTP OK for localhost testing
- ✅ Use mock JWT (no real secrets)

**Phase 2+ (Production):**
- ✅ HTTPS enforced (SSL certificate)
- ✅ HSTS header: `Strict-Transport-Security: max-age=31536000`
- ✅ No HTTP fallback (redirect to HTTPS)
- ✅ Real JWT with signed credentials

---

## 🔑 JWT Token Management

### Token Structure

```
Header.Payload.Signature

Example:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJuaXAiOiIxMDAxIiwicm9sZSI6ImVtcGxveWVlIiwibWFuYWdlcl9pZCI6MiwiaWF0IjoxNjkzMjAwMDAwLCJleHAiOjE2OTMyODYwMDB9
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

### Payload (Phase 2)

```json
{
  "nip": "1001",
  "role": "employee",
  "manager_id": 2,
  "department_id": 1,
  "user_id": 1,
  "iat": 1693200000,
  "exp": 1693286400
}
```

### Implementation

```typescript
// server.ts - Generate token
import jwt from 'jsonwebtoken';

const token = jwt.sign(
  {
    nip: user.nip,
    role: user.role,
    manager_id: user.manager_id,
    department_id: user.department_id,
    user_id: user.id
  },
  process.env.JWT_SECRET,  // From .env, never hardcode
  { expiresIn: '7d' }       // 7-day expiry
);

// client.ts - Verify token in HTTP requests
// Add to every API call
const headers = {
  'Authorization': `Bearer ${token}`,
  'Content-Type': 'application/json'
};

// middleware/verify-token.ts - Backend verification
export function verifyToken(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader) {
    return res.status(401).json({ error: 'No token provided' });
  }
  
  const token = authHeader.split(' ')[1];  // Extract from "Bearer <token>"
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid token' });
  }
}
```

### Token Refresh (Optional Phase 2)

```typescript
// POST /api/auth/refresh
export async function refreshToken(req, res) {
  const { refreshToken } = req.body;
  
  try {
    const decoded = jwt.verify(refreshToken, process.env.REFRESH_TOKEN_SECRET);
    const newToken = jwt.sign({...}, process.env.JWT_SECRET, { expiresIn: '7d' });
    res.json({ token: newToken });
  } catch (err) {
    res.status(401).json({ error: 'Invalid refresh token' });
  }
}
```

---

## 🛡️ Common Security Threats & Mitigations

### 1. SQL Injection

**Threat:** Attacker inputs `' OR '1'='1` to bypass queries

**Mitigation:**
```typescript
// ❌ WRONG - Vulnerable to SQL injection
const query = `SELECT * FROM employees WHERE nip = '${req.body.nip}'`;

// ✅ CORRECT - Parameterized query
const query = 'SELECT * FROM employees WHERE nip = ?';
db.query(query, [req.body.nip]);
```

### 2. Cross-Site Scripting (XSS)

**Threat:** Attacker injects `<script>alert('hacked')</script>` in form

**Mitigation:**
```typescript
// Angular auto-sanitizes HTML by default
// But be explicit if needed:
import { DomSanitizer } from '@angular/platform-browser';

constructor(private sanitizer: DomSanitizer) {}

// Sanitize untrusted data
safeHtml = this.sanitizer.sanitize(SecurityContext.HTML, userInput);
```

### 3. Cross-Site Request Forgery (CSRF)

**Threat:** Malicious site makes unauthorized requests on behalf of user

**Mitigation (Phase 2):**
```typescript
// Backend: Generate & verify CSRF token
app.use(csrf());  // express-csrf middleware

// Frontend: Include token in POST requests
const token = document.querySelector('meta[name="csrf-token"]')?.content;
headers = {
  'X-CSRF-Token': token,
  'Content-Type': 'application/json'
};
```

### 4. Broken Authentication

**Threat:** Weak passwords, session fixation, no logout

**Mitigation:**
- ✅ Password hashing (bcrypt)
- ✅ Session timeout (30 min)
- ✅ Secure logout (clear token)
- ✅ No password in URL/logs
- ✅ HTTPS for login (Phase 2+)

### 5. Sensitive Data Exposure

**Threat:** Hardcoded API keys, passwords in code

**Mitigation:**
- ✅ Use `.env` file (never commit to git)
- ✅ Add `.env` to `.gitignore`
- ✅ Environment-specific configs
- ✅ Secrets in CI/CD (Phase 3+)

**Example .env (DO NOT COMMIT):**
```
DB_SERVER=your-sql-server-host
DB_USER=sa
DB_PASSWORD=your-secure-password
JWT_SECRET=your-secret-key-min-32-chars-long
PORT=3000
NODE_ENV=production
```

### 6. Insecure Direct Object References (IDOR)

**Threat:** User accesses other user's data via `/api/leave/999`

**Mitigation:**
```typescript
// ✅ CORRECT - Verify user owns resource
router.get('/leave/:id', verifyToken, async (req, res) => {
  const leave = await LeaveRequest.findById(req.params.id);
  
  // Check: Only employee, manager of employee, or admin can view
  if (
    leave.employee_id !== req.user.user_id &&           // Not own request
    leave.employee_id !== req.user.manager_id &&        // Manager not of this employee
    req.user.role !== 'admin'                           // Not admin
  ) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  res.json(leave);
});
```

---

## 📋 Security Checklist

### Phase 1 (Development)
- [ ] No hardcoded passwords/API keys in code
- [ ] `.env` file created & in `.gitignore`
- [ ] Mock JWT tokens only
- [ ] Form validation (client-side)
- [ ] AuthGuard on routes
- [ ] localStorage for token (Phase 1 only — upgrade Phase 2)

### Phase 2 (Backend & Integration)
- [ ] HTTPS enabled (SSL certificate)
- [ ] Password hashing (bcrypt) on backend
- [ ] JWT signed with strong secret (min 32 chars)
- [ ] Token refresh logic (optional)
- [ ] Session timeout implemented
- [ ] Role-based access enforced (backend)
- [ ] Parameterized queries (SQL injection prevention)
- [ ] CORS configured (whitelist origins)
- [ ] Rate limiting (prevent brute force)
- [ ] Audit logging (all approval actions logged)

### Phase 3 (Production)
- [ ] Security audit completed (OWASP Top 10)
- [ ] Penetration testing (external firm)
- [ ] Secrets in environment variables (not code)
- [ ] Database encryption at rest (optional — Phase 3+)
- [ ] Secure storage on mobile (Capacitor Storage)
- [ ] API rate limiting
- [ ] WAF/DDoS protection (infrastructure team)
- [ ] Incident response plan

---

## 🔍 Audit & Compliance

### Audit Logging

**Log all approval actions:**
```typescript
// audit_logs table
{
  id: auto,
  user_id: who,
  action: 'approve_leave' | 'reject_pr' | 'login' | 'logout',
  table_name: 'leave_requests' | 'purchase_orders',
  record_id: leave_id / po_id,
  old_value: before,
  new_value: after,
  timestamp: now,
  ip_address: request_ip
}
```

### Privacy & Compliance

- ✅ GDPR: Data export & deletion on request (Phase 3)
- ✅ No third-party tracking (analytics only aggregated data)
- ✅ Data retention: payslips 7 years (tax requirement)
- ✅ Breach notification: 72 hours to users (if data exposed)
- ✅ Privacy policy: Transparent about data collection

---

## 📞 Security Incident Response

**If security issue found:**

1. **Assess severity:**
   - Critical: Immediate access to production data
   - High: Can bypass authentication
   - Medium: Data leak via API
   - Low: Denial of service

2. **Contain:**
   - Disable affected account (if compromised)
   - Rotate credentials
   - Take affected service offline (if critical)

3. **Investigate:**
   - Check audit logs
   - Determine attack vector
   - Assess data exposure

4. **Notify:**
   - Inform stakeholders
   - Prepare user communication (if needed)
   - Document incident

5. **Fix & Deploy:**
   - Apply patch
   - Test security fix
   - Deploy to production
   - Verify fix

6. **Post-Mortem:**
   - Document lessons learned
   - Update security procedures

---

## 📚 References

- **OWASP Top 10:** https://owasp.org/www-project-top-ten/
- **JWT.io:** https://jwt.io (token debugging)
- **bcryptjs:** https://github.com/dcodeIO/bcrypt.js
- **NIST Guidelines:** https://pages.nist.gov/800-63-3/

---

**Last Updated:** 2026-08-28  
**Owner:** Security Team / Backend Lead  
**Next Review:** After Phase 2 UAT
