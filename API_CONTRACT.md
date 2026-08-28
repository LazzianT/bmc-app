# API Contract — HR & Purchasing Mobile App

**REST API Endpoints | Request/Response Format | Authentication | Error Handling**

---

## 📋 API Overview

- **Base URL:** `https://api.hr-app.com` (Phase 2+ production) / `http://localhost:3000` (development)
- **Protocol:** REST over HTTPS (Phase 2+)
- **Authentication:** JWT Bearer token
- **Response Format:** JSON
- **Pagination:** Optional limit/offset parameters
- **Error Handling:** Standard HTTP status codes + error payload

---

## 🔐 Authentication

### Login

**Request:**
```
POST /api/auth/login
Content-Type: application/json

{
  "nip": "1001",
  "password": "150595"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "nip": "1001",
    "name": "Andi Wijaya",
    "position": "Staff",
    "department": "IT",
    "departmentId": 1,
    "role": "employee",
    "managerId": 2,
    "isActive": true
  },
  "expiresIn": 604800
}
```

**Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": "Invalid NIP or password",
  "code": "AUTH_INVALID"
}
```

### Get Current User Profile

**Request:**
```
GET /api/auth/profile
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "nip": "1001",
    "name": "Andi Wijaya",
    "position": "Staff",
    "department": "IT",
    "departmentId": 1,
    "role": "employee",
    "managerId": 2,
    "isActive": true
  }
}
```

### Logout

**Request:**
```
POST /api/auth/logout
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

## 🗂️ Leave Endpoints

### List Own Leave Requests

**Request:**
```
GET /api/leave?page=1&limit=10&status=pending&type=cuti_tahunan
Authorization: Bearer {token}
```

**Query Parameters:**
- `page` (optional): Page number (default 1)
- `limit` (optional): Items per page (default 10)
- `status` (optional): Filter by status (pending, approved, rejected, cancelled)
- `type` (optional): Filter by type (cuti_tahunan, izin_pribadi, sakit, cuti_darurat)
- `startDate` (optional): Filter from date (YYYY-MM-DD)
- `endDate` (optional): Filter to date (YYYY-MM-DD)

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "employeeId": 1,
      "employeeName": "Andi Wijaya",
      "type": "cuti_tahunan",
      "startDate": "2026-09-01",
      "endDate": "2026-09-03",
      "duration": 3,
      "reason": "Liburan keluarga",
      "status": "pending",
      "createdAt": "2026-08-28T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 1,
    "totalPages": 1
  }
}
```

### Get Leave Detail

**Request:**
```
GET /api/leave/{id}
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "employeeId": 1,
    "employeeName": "Andi Wijaya",
    "type": "cuti_tahunan",
    "startDate": "2026-09-01",
    "endDate": "2026-09-03",
    "duration": 3,
    "reason": "Liburan keluarga",
    "attachmentUrl": null,
    "status": "pending",
    "approvedBy": null,
    "approverName": null,
    "approvalDate": null,
    "rejectionReason": null,
    "createdAt": "2026-08-28T10:30:00Z",
    "updatedAt": "2026-08-28T10:30:00Z"
  }
}
```

### Submit Leave Request

**Request:**
```
POST /api/leave
Authorization: Bearer {token}
Content-Type: application/json

{
  "type": "cuti_tahunan",
  "startDate": "2026-09-01",
  "endDate": "2026-09-03",
  "reason": "Liburan keluarga ke Bali",
  "attachmentUrl": null
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Leave request submitted successfully",
  "data": {
    "id": 1,
    "status": "pending",
    "createdAt": "2026-08-28T10:30:00Z"
  }
}
```

**Response (400 Bad Request):**
```json
{
  "success": false,
  "error": "Validation failed",
  "errors": {
    "startDate": "Cannot be in the past",
    "reason": "Minimum 10 characters required"
  }
}
```

### Approve Leave (Manager Only)

**Request:**
```
PUT /api/leave/{id}/approve
Authorization: Bearer {token}
Content-Type: application/json

{}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Leave request approved",
  "data": {
    "id": 1,
    "status": "approved",
    "approvedBy": 2,
    "approverName": "Budi Santoso",
    "approvalDate": "2026-08-28T14:00:00Z",
    "updatedAt": "2026-08-28T14:00:00Z"
  }
}
```

### Reject Leave (Manager Only)

**Request:**
```
PUT /api/leave/{id}/reject
Authorization: Bearer {token}
Content-Type: application/json

{
  "rejectionReason": "Sudah ada kegiatan kantor yang penting"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Leave request rejected",
  "data": {
    "id": 1,
    "status": "rejected",
    "approvedBy": 2,
    "approverName": "Budi Santoso",
    "rejectionReason": "Sudah ada kegiatan kantor yang penting",
    "updatedAt": "2026-08-28T14:00:00Z"
  }
}
```

### Get Pending Approvals (Manager Only)

**Request:**
```
GET /api/leave/pending?page=1&limit=10
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "employeeId": 1,
      "employeeName": "Andi Wijaya",
      "type": "cuti_tahunan",
      "startDate": "2026-09-01",
      "endDate": "2026-09-03",
      "duration": 3,
      "reason": "Liburan keluarga",
      "status": "pending",
      "createdAt": "2026-08-28T10:30:00Z"
    }
  ],
  "pagination": { "page": 1, "limit": 10, "total": 1, "totalPages": 1 }
}
```

---

## 📦 Purchase Request Endpoints

### List Purchase Requests

**Request:**
```
GET /api/pr?status=pending&category=equipment
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "prNumber": "PR-2026-08-001",
      "itemDescription": "Mouse Logitech MX Master 3S",
      "quantity": 10,
      "estimatedCost": 500000,
      "category": "equipment",
      "businessReason": "Penggantian mouse yang rusak",
      "status": "pending",
      "createdAt": "2026-08-27T11:00:00Z"
    }
  ],
  "pagination": { "page": 1, "limit": 10, "total": 1, "totalPages": 1 }
}
```

### Create Purchase Request

**Request:**
```
POST /api/pr
Authorization: Bearer {token}
Content-Type: application/json

{
  "itemDescription": "Mouse Logitech MX Master 3S",
  "quantity": 10,
  "estimatedCost": 500000,
  "category": "equipment",
  "businessReason": "Penggantian mouse yang rusak",
  "attachmentUrl": null
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "Purchase request created",
  "data": {
    "id": 1,
    "prNumber": "PR-2026-08-001",
    "status": "pending",
    "createdAt": "2026-08-27T11:00:00Z"
  }
}
```

### Approve Purchase Request (Manager Only)

**Request:**
```
PUT /api/pr/{id}/approve
Authorization: Bearer {token}

{}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "PR approved",
  "data": {
    "id": 1,
    "status": "approved",
    "approvedBy": 2,
    "approvalDate": "2026-08-28T09:00:00Z"
  }
}
```

### Create PO from Approved PR (Manager Only)

**Request:**
```
POST /api/pr/{id}/create-po
Authorization: Bearer {token}
Content-Type: application/json

{
  "vendor": "PT Teknologi Maju",
  "totalAmount": 5000000,
  "deliveryDate": "2026-09-15",
  "notes": "Segera kirim ke warehouse"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "message": "PO created from PR",
  "data": {
    "poId": 1,
    "poNumber": "PO-2026-08-001",
    "prStatus": "po_created",
    "createdAt": "2026-08-28T09:30:00Z"
  }
}
```

---

## 📋 Purchase Order Endpoints

### List Purchase Orders

**Request:**
```
GET /api/po?status=pending&vendor=PT%20Teknologi
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "poNumber": "PO-2026-08-001",
      "prNumber": "PR-2026-08-001",
      "vendor": "PT Teknologi Maju",
      "totalAmount": 5000000,
      "deliveryDate": "2026-09-15",
      "status": "pending",
      "createdAt": "2026-08-28T09:30:00Z"
    }
  ],
  "pagination": { "page": 1, "limit": 10, "total": 1, "totalPages": 1 }
}
```

### Approve Purchase Order (Manager Only)

**Request:**
```
PUT /api/po/{id}/approve
Authorization: Bearer {token}

{}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "PO approved",
  "data": {
    "id": 1,
    "status": "approved",
    "approvedBy": 2,
    "approvalDate": "2026-08-28T10:00:00Z"
  }
}
```

### Update PO Status

**Request:**
```
PUT /api/po/{id}/status
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "sent"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "PO status updated",
  "data": {
    "id": 1,
    "status": "sent",
    "updatedAt": "2026-08-28T14:00:00Z"
  }
}
```

---

## 💰 Payslip Endpoints

### List Payslips

**Request:**
```
GET /api/payslip?year=2026&month=8
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "employeeId": 1,
      "employeeName": "Andi Wijaya",
      "periodYear": 2026,
      "periodMonth": 8,
      "periodDisplay": "August 2026",
      "basicSalary": 5000000,
      "allowances": 1500000,
      "deductions": 750000,
      "netSalary": 5750000,
      "createdAt": "2026-09-01T08:00:00Z"
    }
  ]
}
```

### Get Payslip Detail

**Request:**
```
GET /api/payslip/{id}
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "employeeId": 1,
    "employeeName": "Andi Wijaya",
    "periodYear": 2026,
    "periodMonth": 8,
    "periodDisplay": "August 2026",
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
    "netSalary": 5750000,
    "filePath": "/payslips/2026-08-001.pdf",
    "createdAt": "2026-09-01T08:00:00Z"
  }
}
```

### Download Payslip (Phase 2)

**Request:**
```
GET /api/payslip/{id}/download
Authorization: Bearer {token}
```

**Response (200 OK):**
```
[Binary PDF file]
Content-Disposition: attachment; filename="payslip-2026-08.pdf"
```

---

## 🏢 Department Endpoints

### Get Department Hierarchy

**Request:**
```
GET /api/departments?includeSubdepartments=true
Authorization: Bearer {token}
```

**Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "IT",
      "parentId": null,
      "subdepartments": [
        {
          "id": 2,
          "name": "Backend",
          "parentId": 1
        },
        {
          "id": 3,
          "name": "Frontend",
          "parentId": 1
        }
      ]
    },
    {
      "id": 4,
      "name": "HR",
      "parentId": null,
      "subdepartments": []
    }
  ]
}
```

---

## 🔄 HTTP Status Codes

| Code | Meaning | Example |
|------|---------|---------|
| 200 | OK | Request successful |
| 201 | Created | Resource created (PR, PO, leave) |
| 400 | Bad Request | Validation error, invalid input |
| 401 | Unauthorized | Missing or invalid token |
| 403 | Forbidden | No permission (e.g., employee trying to approve) |
| 404 | Not Found | Resource not found (leave/PR/PO) |
| 409 | Conflict | Business logic violation (e.g., duplicate NIP) |
| 500 | Server Error | Backend error |
| 503 | Service Unavailable | Database connection failure |

---

## 📊 Error Response Format

```json
{
  "success": false,
  "error": "Human-readable error message",
  "code": "ERROR_CODE_CONSTANT",
  "details": {
    "field": "specific error detail"
  },
  "timestamp": "2026-08-28T14:00:00Z"
}
```

**Common Error Codes:**
- `AUTH_INVALID` — Invalid NIP/password
- `AUTH_TOKEN_EXPIRED` — JWT token expired
- `AUTH_UNAUTHORIZED` — No token provided
- `VALIDATION_ERROR` — Input validation failed
- `FORBIDDEN` — User doesn't have permission
- `NOT_FOUND` — Resource not found
- `CONFLICT` — Business rule violation
- `SERVER_ERROR` — Backend error

---

## 🔐 Authentication Header

All endpoints (except `/api/auth/login`) require:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**If missing or invalid:**
```json
{
  "success": false,
  "error": "Missing or invalid token",
  "code": "AUTH_UNAUTHORIZED"
}
```

---

## 📌 Pagination

For list endpoints, use query parameters:

```
GET /api/leave?page=2&limit=20
```

**Response includes:**
```json
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 105,
    "totalPages": 6
  }
}
```

---

## 🧪 Testing Endpoints (Postman / cURL)

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"nip":"1001","password":"150595"}'
```

### List Leave
```bash
curl -X GET "http://localhost:3000/api/leave?status=pending" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Submit Leave
```bash
curl -X POST http://localhost:3000/api/leave \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type":"cuti_tahunan",
    "startDate":"2026-09-01",
    "endDate":"2026-09-03",
    "reason":"Liburan keluarga"
  }'
```

---

**Last Updated:** 2026-08-28  
**Owner:** Backend Lead / API Architect  
**Next Review:** After Phase 2 implementation
