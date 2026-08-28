# Database Schema — HR & Purchasing Mobile App

**SQL Server on-premise | DDL & Entity Relationship Diagram**

---

## 📊 Entity Relationship Diagram (ERD)

```
┌─────────────────────┐
│   departments       │
├─────────────────────┤
│ id (PK)             │◄─────┐
│ name                │      │
│ parent_id (FK)      │─────→│ (self-reference)
│ description         │      │
│ is_active           │      │
│ created_at          │      │
│ updated_at          │      │
└─────────────────────┘      │
       ▲                       │
       │                       │
       │ department_id         │
       │                       │
┌──────┴──────────────────────┴──┐
│      employees                  │
├─────────────────────────────────┤
│ id (PK)                         │
│ nip (UNIQUE)                    │◄────────┐
│ password_hash                   │         │
│ name                            │         │
│ birthdate                       │         │
│ position                        │         │
│ department_id (FK)              │         │
│ manager_id (FK)                 │─────────┤ (self-reference)
│ role                            │         │
│ is_active                       │         │
│ created_at                      │         │
│ updated_at                      │         │
└─────────────────────────────────┘         │
       ▲                                    │
       │                                    │
       │ employee_id                        │
       │ approved_by                        │
       │                                    │
┌──────┴──────────────────┐                │
│ leave_requests          │                │
├─────────────────────────┤                │
│ id (PK)                 │                │
│ employee_id (FK)        │────────────────┘
│ type                    │
│ start_date              │
│ end_date                │
│ duration                │
│ reason                  │
│ attachment_url          │
│ status                  │
│ approved_by (FK)        │
│ approval_date           │
│ rejection_reason        │
│ created_at              │
│ updated_at              │
└─────────────────────────┘

┌──────────────────────┐
│ purchase_requests    │
├──────────────────────┤
│ id (PK)              │
│ pr_number (UNIQUE)   │
│ employee_id (FK)     │────┐
│ item_description     │    │
│ quantity             │    │
│ estimated_cost       │    │
│ category             │    │
│ business_reason      │    │
│ attachment_url       │    │
│ status               │    │
│ approved_by (FK)     │    │
│ approval_date        │    │
│ rejection_reason     │    │
│ created_at           │    │
│ updated_at           │    │
└──────────────────────┘    │
       ▲                     │
       │ pr_id               │
       │                     │
┌──────┴───────────────────┐│
│ purchase_orders         ││
├────────────────────────┤│
│ id (PK)                 ││
│ po_number (UNIQUE)      ││
│ pr_id (FK)              ││
│ created_by (FK)         ├┘
│ vendor                  │
│ total_amount            │
│ delivery_date           │
│ notes                   │
│ status                  │
│ approved_by (FK)        │
│ approval_date           │
│ rejection_reason        │
│ created_at              │
│ updated_at              │
└────────────────────────┘

┌──────────────────────┐
│ payslips             │
├──────────────────────┤
│ id (PK)              │
│ employee_id (FK)     │
│ period_year          │
│ period_month         │
│ basic_salary         │
│ allowances           │
│ deductions           │
│ net_salary           │
│ file_path            │
│ json_data            │
│ created_at           │
│ updated_at           │
└──────────────────────┘

┌──────────────────────┐
│ audit_logs           │
├──────────────────────┤
│ id (PK)              │
│ user_id (FK)         │
│ action               │
│ table_name           │
│ record_id            │
│ old_value            │
│ new_value            │
│ ip_address           │
│ timestamp            │
└──────────────────────┘
```

---

## 🗄️ Table Definitions

### Table: departments

```sql
CREATE TABLE departments (
  id INT PRIMARY KEY IDENTITY(1,1),
  name NVARCHAR(100) NOT NULL,
  parent_id INT NULL FOREIGN KEY REFERENCES departments(id),
  description NVARCHAR(255) NULL,
  is_active BIT DEFAULT 1,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_parent_id (parent_id),
  INDEX idx_is_active (is_active)
);
```

**Purpose:** Hierarchical department structure (tree)  
**Example data:**
```
id=1, name='IT', parent_id=NULL → root department
id=2, name='Backend', parent_id=1 → sub-department of IT
id=3, name='Frontend', parent_id=1 → sub-department of IT
id=4, name='HR', parent_id=NULL → root department
```

---

### Table: employees

```sql
CREATE TABLE employees (
  id INT PRIMARY KEY IDENTITY(1,1),
  nip NVARCHAR(20) UNIQUE NOT NULL,
  password_hash NVARCHAR(255) NOT NULL,
  name NVARCHAR(100) NOT NULL,
  birthdate DATE NOT NULL,
  position NVARCHAR(100) NULL,
  department_id INT NOT NULL FOREIGN KEY REFERENCES departments(id),
  manager_id INT NULL FOREIGN KEY REFERENCES employees(id),
  role NVARCHAR(20) NOT NULL 
       CHECK (role IN ('employee', 'manager', 'admin')),
  is_active BIT DEFAULT 1,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_nip (nip),
  INDEX idx_department_id (department_id),
  INDEX idx_manager_id (manager_id),
  INDEX idx_role (role),
  INDEX idx_is_active (is_active)
);
```

**Purpose:** Employee master data, authentication credentials  
**Example data:**
```
id=1, nip='1001', name='Andi Wijaya', birthdate='1995-05-15', 
  department_id=1, manager_id=2, role='employee', is_active=1

id=2, nip='1002', name='Budi Santoso', birthdate='1991-08-20',
  department_id=1, manager_id=3, role='manager', is_active=1

id=3, nip='1003', name='Citra Dewi', birthdate='1985-12-10',
  department_id=4, manager_id=NULL, role='admin', is_active=1
```

---

### Table: leave_requests

```sql
CREATE TABLE leave_requests (
  id INT PRIMARY KEY IDENTITY(1,1),
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  type NVARCHAR(50) NOT NULL 
       CHECK (type IN ('cuti_tahunan', 'izin_pribadi', 'sakit', 'cuti_darurat')),
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  duration INT NOT NULL,  -- in working days, auto-calculated
  reason NVARCHAR(500) NOT NULL,
  attachment_url NVARCHAR(500) NULL,
  status NVARCHAR(20) NOT NULL DEFAULT 'pending'
         CHECK (status IN ('pending', 'approved', 'rejected', 'cancelled')),
  approved_by INT NULL FOREIGN KEY REFERENCES employees(id),
  approval_date DATETIME NULL,
  rejection_reason NVARCHAR(500) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_employee_id (employee_id),
  INDEX idx_status (status),
  INDEX idx_start_date (start_date),
  INDEX idx_approved_by (approved_by)
);
```

**Purpose:** Leave requests (cuti/izin) dengan approval workflow  
**Example data:**
```
id=1, employee_id=1, type='cuti_tahunan', start_date='2026-09-01',
  end_date='2026-09-03', duration=3, reason='Liburan keluarga',
  status='pending', created_at='2026-08-28 10:30:00'

id=2, employee_id=1, type='izin_pribadi', start_date='2026-08-30',
  end_date='2026-08-30', duration=1, reason='Urusan pribadi',
  status='approved', approved_by=2, approval_date='2026-08-28 14:00:00'
```

---

### Table: purchase_requests

```sql
CREATE TABLE purchase_requests (
  id INT PRIMARY KEY IDENTITY(1,1),
  pr_number NVARCHAR(20) UNIQUE NOT NULL,  -- Auto-generated: PR-YYYY-MM-XXXXX
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  item_description NVARCHAR(200) NOT NULL,
  quantity INT NOT NULL CHECK (quantity >= 1),
  estimated_cost DECIMAL(15,2) NOT NULL CHECK (estimated_cost >= 0),
  category NVARCHAR(50) NOT NULL
           CHECK (category IN ('office_supply', 'equipment', 'software', 'services', 'other')),
  business_reason NVARCHAR(500) NOT NULL,
  attachment_url NVARCHAR(500) NULL,
  status NVARCHAR(20) NOT NULL DEFAULT 'pending'
         CHECK (status IN ('pending', 'approved', 'rejected', 'po_created')),
  approved_by INT NULL FOREIGN KEY REFERENCES employees(id),
  approval_date DATETIME NULL,
  rejection_reason NVARCHAR(500) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_pr_number (pr_number),
  INDEX idx_employee_id (employee_id),
  INDEX idx_status (status),
  INDEX idx_category (category)
);
```

**Purpose:** Purchase request untuk item/service yang dibutuhkan  
**Example data:**
```
id=1, pr_number='PR-2026-08-001', employee_id=1,
  item_description='Mouse Logitech MX Master 3S', quantity=10,
  estimated_cost=500000, category='equipment',
  business_reason='Penggantian mouse yang rusak',
  status='pending'
```

---

### Table: purchase_orders

```sql
CREATE TABLE purchase_orders (
  id INT PRIMARY KEY IDENTITY(1,1),
  po_number NVARCHAR(20) UNIQUE NOT NULL,  -- Auto-generated: PO-YYYY-MM-XXXXX
  pr_id INT NOT NULL FOREIGN KEY REFERENCES purchase_requests(id),
  created_by INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  vendor NVARCHAR(200) NOT NULL,
  total_amount DECIMAL(15,2) NOT NULL CHECK (total_amount >= 0),
  delivery_date DATE NOT NULL,
  notes NVARCHAR(500) NULL,
  status NVARCHAR(20) NOT NULL DEFAULT 'pending'
         CHECK (status IN ('draft', 'pending', 'approved', 'sent', 'delivered', 'cancelled')),
  approved_by INT NULL FOREIGN KEY REFERENCES employees(id),
  approval_date DATETIME NULL,
  rejection_reason NVARCHAR(500) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_po_number (po_number),
  INDEX idx_pr_id (pr_id),
  INDEX idx_status (status),
  INDEX idx_created_by (created_by)
);
```

**Purpose:** Purchase order formal order ke vendor dari approved PR  
**Example data:**
```
id=1, po_number='PO-2026-08-001', pr_id=1, created_by=2,
  vendor='PT Teknologi Maju', total_amount=5000000,
  delivery_date='2026-09-15', status='approved'
```

---

### Table: payslips

```sql
CREATE TABLE payslips (
  id INT PRIMARY KEY IDENTITY(1,1),
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  period_year INT NOT NULL,
  period_month INT NOT NULL CHECK (period_month >= 1 AND period_month <= 12),
  basic_salary DECIMAL(15,2) NOT NULL,
  allowances DECIMAL(15,2) NOT NULL,
  deductions DECIMAL(15,2) NOT NULL,
  net_salary DECIMAL(15,2) NOT NULL,
  file_path NVARCHAR(500) NULL,  -- Path to PDF/image file
  json_data NVARCHAR(MAX) NULL,  -- JSON breakdown (alternative to file)
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_employee_id (employee_id),
  INDEX idx_period (period_year, period_month),
  UNIQUE (employee_id, period_year, period_month)  -- One payslip per month per employee
);
```

**Purpose:** Monthly salary slips  
**Example data:**
```
id=1, employee_id=1, period_year=2026, period_month=8,
  basic_salary=5000000, allowances=1500000, deductions=750000,
  net_salary=5750000, json_data='{"basic":5000000,...}'

JSON_DATA structure:
{
  "basicSalary": 5000000,
  "allowanceTransport": 500000,
  "allowanceMeal": 750000,
  "allowanceOther": 250000,
  "totalAllowances": 1500000,
  "deductionTax": 500000,
  "deductionInsurance": 200000,
  "deductionLoan": 50000,
  "deductionOther": 0,
  "totalDeductions": 750000,
  "netSalary": 5750000
}
```

---

### Table: audit_logs

```sql
CREATE TABLE audit_logs (
  id INT PRIMARY KEY IDENTITY(1,1),
  user_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  action NVARCHAR(50) NOT NULL,  -- 'login', 'logout', 'approve_leave', 'reject_pr', etc
  table_name NVARCHAR(50) NULL,  -- 'leave_requests', 'purchase_orders', etc
  record_id INT NULL,             -- ID of affected record
  old_value NVARCHAR(MAX) NULL,  -- JSON of previous values
  new_value NVARCHAR(MAX) NULL,  -- JSON of new values
  ip_address NVARCHAR(50) NULL,  -- User's IP address
  timestamp DATETIME DEFAULT GETDATE(),
  
  -- Indexes
  INDEX idx_user_id (user_id),
  INDEX idx_action (action),
  INDEX idx_timestamp (timestamp),
  INDEX idx_table_name (table_name)
);
```

**Purpose:** Audit trail untuk compliance & security  
**Example data:**
```
id=1, user_id=2, action='approve_leave', table_name='leave_requests',
  record_id=1, new_value='{"status":"approved","approved_by":2}',
  timestamp='2026-08-28 14:00:00'
```

---

## 🔧 SQL Initialization Script

```sql
-- Run ini di SQL Server management studio untuk create semua tables

-- 1. Departments
CREATE TABLE departments (
  id INT PRIMARY KEY IDENTITY(1,1),
  name NVARCHAR(100) NOT NULL,
  parent_id INT NULL FOREIGN KEY REFERENCES departments(id),
  description NVARCHAR(255) NULL,
  is_active BIT DEFAULT 1,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  INDEX idx_parent_id (parent_id),
  INDEX idx_is_active (is_active)
);

-- 2. Employees
CREATE TABLE employees (
  id INT PRIMARY KEY IDENTITY(1,1),
  nip NVARCHAR(20) UNIQUE NOT NULL,
  password_hash NVARCHAR(255) NOT NULL,
  name NVARCHAR(100) NOT NULL,
  birthdate DATE NOT NULL,
  position NVARCHAR(100) NULL,
  department_id INT NOT NULL FOREIGN KEY REFERENCES departments(id),
  manager_id INT NULL FOREIGN KEY REFERENCES employees(id),
  role NVARCHAR(20) NOT NULL CHECK (role IN ('employee', 'manager', 'admin')),
  is_active BIT DEFAULT 1,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  INDEX idx_nip (nip),
  INDEX idx_department_id (department_id),
  INDEX idx_manager_id (manager_id)
);

-- 3. Leave Requests
CREATE TABLE leave_requests (
  id INT PRIMARY KEY IDENTITY(1,1),
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  type NVARCHAR(50) NOT NULL CHECK (type IN ('cuti_tahunan', 'izin_pribadi', 'sakit', 'cuti_darurat')),
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  duration INT NOT NULL,
  reason NVARCHAR(500) NOT NULL,
  attachment_url NVARCHAR(500) NULL,
  status NVARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'rejected', 'cancelled')),
  approved_by INT NULL FOREIGN KEY REFERENCES employees(id),
  approval_date DATETIME NULL,
  rejection_reason NVARCHAR(500) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  INDEX idx_employee_id (employee_id),
  INDEX idx_status (status)
);

-- 4. Purchase Requests
CREATE TABLE purchase_requests (
  id INT PRIMARY KEY IDENTITY(1,1),
  pr_number NVARCHAR(20) UNIQUE NOT NULL,
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  item_description NVARCHAR(200) NOT NULL,
  quantity INT NOT NULL CHECK (quantity >= 1),
  estimated_cost DECIMAL(15,2) NOT NULL CHECK (estimated_cost >= 0),
  category NVARCHAR(50) NOT NULL CHECK (category IN ('office_supply', 'equipment', 'software', 'services', 'other')),
  business_reason NVARCHAR(500) NOT NULL,
  attachment_url NVARCHAR(500) NULL,
  status NVARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'rejected', 'po_created')),
  approved_by INT NULL FOREIGN KEY REFERENCES employees(id),
  approval_date DATETIME NULL,
  rejection_reason NVARCHAR(500) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  INDEX idx_pr_number (pr_number),
  INDEX idx_status (status)
);

-- 5. Purchase Orders
CREATE TABLE purchase_orders (
  id INT PRIMARY KEY IDENTITY(1,1),
  po_number NVARCHAR(20) UNIQUE NOT NULL,
  pr_id INT NOT NULL FOREIGN KEY REFERENCES purchase_requests(id),
  created_by INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  vendor NVARCHAR(200) NOT NULL,
  total_amount DECIMAL(15,2) NOT NULL CHECK (total_amount >= 0),
  delivery_date DATE NOT NULL,
  notes NVARCHAR(500) NULL,
  status NVARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('draft', 'pending', 'approved', 'sent', 'delivered', 'cancelled')),
  approved_by INT NULL FOREIGN KEY REFERENCES employees(id),
  approval_date DATETIME NULL,
  rejection_reason NVARCHAR(500) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  INDEX idx_po_number (po_number),
  INDEX idx_status (status)
);

-- 6. Payslips
CREATE TABLE payslips (
  id INT PRIMARY KEY IDENTITY(1,1),
  employee_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  period_year INT NOT NULL,
  period_month INT NOT NULL CHECK (period_month >= 1 AND period_month <= 12),
  basic_salary DECIMAL(15,2) NOT NULL,
  allowances DECIMAL(15,2) NOT NULL,
  deductions DECIMAL(15,2) NOT NULL,
  net_salary DECIMAL(15,2) NOT NULL,
  file_path NVARCHAR(500) NULL,
  json_data NVARCHAR(MAX) NULL,
  created_at DATETIME DEFAULT GETDATE(),
  updated_at DATETIME DEFAULT GETDATE(),
  UNIQUE (employee_id, period_year, period_month)
);

-- 7. Audit Logs
CREATE TABLE audit_logs (
  id INT PRIMARY KEY IDENTITY(1,1),
  user_id INT NOT NULL FOREIGN KEY REFERENCES employees(id),
  action NVARCHAR(50) NOT NULL,
  table_name NVARCHAR(50) NULL,
  record_id INT NULL,
  old_value NVARCHAR(MAX) NULL,
  new_value NVARCHAR(MAX) NULL,
  ip_address NVARCHAR(50) NULL,
  timestamp DATETIME DEFAULT GETDATE(),
  INDEX idx_user_id (user_id),
  INDEX idx_timestamp (timestamp)
);
```

---

## 🌱 Seed Data (Demo Users)

```sql
-- Insert Demo Departments
INSERT INTO departments (name, parent_id, description, is_active)
VALUES 
  ('IT', NULL, 'Information Technology', 1),
  ('HR', NULL, 'Human Resources', 1),
  ('Finance', NULL, 'Finance & Accounting', 1);

-- Insert Demo Employees
-- Note: password_hash here is placeholder — use bcrypt in real backend
INSERT INTO employees (nip, password_hash, name, birthdate, position, department_id, manager_id, role, is_active)
VALUES 
  ('1001', '$2b$10$[bcrypt_hash_of_150595]', 'Andi Wijaya', '1995-05-15', 'Staff', 1, 2, 'employee', 1),
  ('1002', '$2b$10$[bcrypt_hash_of_200891]', 'Budi Santoso', '1991-08-20', 'Team Lead', 1, 3, 'manager', 1),
  ('1003', '$2b$10$[bcrypt_hash_of_101285]', 'Citra Dewi', '1985-12-10', 'HR Manager', 2, NULL, 'admin', 1);

-- Insert Demo Leave Request
INSERT INTO leave_requests (employee_id, type, start_date, end_date, duration, reason, status)
VALUES 
  (1, 'cuti_tahunan', '2026-09-01', '2026-09-03', 3, 'Liburan keluarga', 'pending');

-- Insert Demo Purchase Request
INSERT INTO purchase_requests (pr_number, employee_id, item_description, quantity, estimated_cost, category, business_reason, status)
VALUES 
  ('PR-2026-08-001', 1, 'Mouse Logitech MX Master 3S', 10, 500000, 'equipment', 'Penggantian yang rusak', 'pending');

-- Insert Demo Payslip
INSERT INTO payslips (employee_id, period_year, period_month, basic_salary, allowances, deductions, net_salary, json_data)
VALUES 
  (1, 2026, 8, 5000000, 1500000, 750000, 5750000, '{"basic":5000000,"allowances":1500000,"deductions":750000,"net":5750000}');
```

---

## 🔍 Query Examples

### Get employee dengan manager info
```sql
SELECT 
  e.id, e.nip, e.name, e.position,
  d.name AS department,
  m.name AS manager_name,
  e.role
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
LEFT JOIN employees m ON e.manager_id = m.id
WHERE e.nip = '1001';
```

### Get pending leave requests untuk manager
```sql
SELECT 
  lr.id, lr.employee_id, e.name, lr.type,
  lr.start_date, lr.end_date, lr.duration, lr.reason,
  lr.status, lr.created_at
FROM leave_requests lr
JOIN employees e ON lr.employee_id = e.id
WHERE lr.status = 'pending' AND e.manager_id = 2;
```

### Get payslip untuk employee
```sql
SELECT * FROM payslips
WHERE employee_id = 1 AND period_year = 2026 AND period_month = 8;
```

### Get audit log untuk approval
```sql
SELECT * FROM audit_logs
WHERE user_id = 2 AND action LIKE 'approve%'
ORDER BY timestamp DESC
LIMIT 10;
```

---

## 📋 Backup & Maintenance

### Regular Backups
```sql
-- Full backup (daily)
BACKUP DATABASE [hr_app_db] 
TO DISK = 'C:\Backups\hr_app_full.bak'

-- Transaction log backup (hourly)
BACKUP LOG [hr_app_db] 
TO DISK = 'C:\Backups\hr_app_log.trn'
```

### Index Maintenance
```sql
-- Rebuild fragmented indexes (weekly)
ALTER INDEX ALL ON leave_requests REBUILD
ALTER INDEX ALL ON purchase_requests REBUILD
ALTER INDEX ALL ON employees REBUILD

-- Update statistics (weekly)
UPDATE STATISTICS employees
UPDATE STATISTICS leave_requests
```

---

**Last Updated:** 2026-08-28  
**Owner:** Database Admin / Backend Lead  
**Next Review:** After Phase 2 development
