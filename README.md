# Hi, I'm Mohd Saif 👋

### Full Stack Developer · MCA · Open to Work

I build **production-oriented full-stack applications** with a focus on backend architecture, authentication, database design, validation, security, and real-world business logic.

Rather than building only tutorial projects, I focus on understanding **why a system is designed a certain way** — from authentication and authorization to transactions, multi-tenancy, financial data integrity, and scalable API architecture.

---

## 🚀 What I Build

* 🔐 Secure authentication & authorization systems
* 🏫 Multi-tenant SaaS applications
* 💰 Financial / fee management modules
* 👥 Role-Based Access Control (RBAC)
* 🧩 Modular REST APIs
* 🗄️ Relational database systems with MySQL
* ✅ Request validation using Zod
* 🔄 Transaction-safe business operations
* ☁️ Production deployments using Railway & Vercel

---

# 🏫 Project 1 — EduSuite | Multi-Tenant School ERP

A **production-oriented School ERP SaaS platform** designed to allow multiple schools to manage their operations from a single application while maintaining strict **tenant-level data isolation**.

### Live Application

**Frontend:** `school-erp-system-iota.vercel.app`

### Core Modules

* Authentication
* User Management
* Student Management
* Teacher Management
* Class & Section Management
* Attendance
* Academic Year
* Fee Management
* Role-Based Access Control

---

## 🏢 Multi-Tenant Architecture

The ERP follows a **shared-database multi-tenant architecture**.

Every school has its own `school_id`, and tenant isolation is enforced at the backend/database query level.

```text
Client Request
      ↓
JWT
      ↓
verifyToken Middleware
      ↓
req.user = {
    userId,
    email,
    role,
    schoolId
}
      ↓
Controller
      ↓
Service
      ↓
Repository
      ↓
SQL Query + school_id
      ↓
School-specific data
```

### 🔐 Why this matters

The client does **not** decide which school it belongs to.

Instead:

```js
const schoolId = req.user.schoolId;
```

The `schoolId` comes from the verified JWT payload.

This prevents a user from simply changing:

```text
/schools/12/students
```

to:

```text
/schools/13/students
```

and accessing another school's data.

---

# 🔐 Authentication Architecture

Authentication is built using:

* JWT
* bcrypt
* Middleware
* Role-Based Access Control
* Zod validation

### Login Flow

```text
Login Request
     ↓
Zod Validation
     ↓
Find User
     ↓
Compare Password using bcrypt
     ↓
Generate JWT
     ↓
Return Token
```

JWT contains trusted identity information:

```js
{
    userId,
    email,
    role,
    schoolId
}
```

Protected requests then pass through:

```text
verifyToken
     ↓
Verify JWT
     ↓
Decode payload
     ↓
req.user
     ↓
Controller
```

Controllers never trust identity information sent from the client.

---

# 🔑 RBAC — Role Based Access Control

Different users have different permissions.

```text
Admin
 ├── Manage Students
 ├── Manage Teachers
 ├── Collect Fees
 └── Manage Academic Data

Teacher
 ├── View Students
 └── Manage Attendance

Student
 ├── View Profile
 ├── View Attendance
 └── View Fee Information
```

Authorization is handled through middleware instead of duplicating permission logic inside every controller.

```text
Request
   ↓
verifyToken
   ↓
requireRole(...)
   ↓
Controller
```

This keeps authorization centralized and maintainable.

---

# 💰 Fee Management — Financial Core

The Fee Management module is designed as a **financially sensitive module**, so the architecture focuses on data integrity, immutable payment history, and transaction safety.

### Planned/Core Capabilities

* Fee structure
* Student fee assignment
* Fee summary
* Installments
* Partial payments
* Payment history
* Late fees
* Concessions
* Scholarships
* Refunds
* Receipts
* Reports & reconciliation
* Audit logs

---

## 🧮 Fee Summary + Payment Ledger

Instead of overwriting a student's payment history, the system separates the **current financial state** from the **payment history**.

### `fee_summary`

One record represents the student's current fee position.

```text
student_id
total_fee
total_paid
total_due
```

`total_due` is maintained using a MySQL **GENERATED column**:

```text
total_due = total_fee - total_paid
```

### `fee_logs`

Every payment creates a new immutable record.

```text
Payment #1 → ₹5,000
Payment #2 → ₹3,000
Payment #3 → ₹2,000
```

The previous payments are never overwritten.

This provides a reliable payment history and makes future reporting, reconciliation, refunds, and auditing much easier.

---

# 💳 Payment Transaction Flow

A payment operation can affect multiple pieces of data, therefore it is treated as an **atomic database transaction**.

```text
Collect Payment
      ↓
BEGIN TRANSACTION
      ↓
Create fee_log
      ↓
Update fee_summary
      ↓
Validate operation
      ↓
COMMIT
```

If something fails:

```text
ROLLBACK
```

So the system does not end up in a state where:

```text
Payment log created
       +
Fee summary not updated
```

This protects financial consistency.

---

# 🧩 Backend Architecture — Controller Service Repository

The backend follows a **CSR (Controller → Service → Repository)** architecture.

```text
Route
  ↓
Middleware
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
MySQL
```

### Controller

Responsible for:

* Request/response handling
* Calling services
* Returning HTTP responses

### Service

Contains:

* Business rules
* Authorization/business decisions
* Transactions
* Cross-module logic

### Repository

Contains:

* SQL queries
* Database operations
* Data access logic

This separation keeps business logic away from controllers and database queries away from services.

---

# ✅ Zod Validation

Incoming request data is validated before reaching business logic.

Example:

```js
const resetPasswordSchema = z.object({
    newPassword: z.string().min(8)
});
```

Validation protects APIs from invalid or unexpected input.

```text
Request
   ↓
Zod
   ↓
Valid Data
   ↓
Controller
   ↓
Service
```

This gives every module a consistent validation layer.

---

# 🔒 Password Security

Passwords are never stored directly.

```text
Plain Password
      ↓
bcrypt
      ↓
Password Hash
      ↓
Database
```

For generated credentials:

```text
Admin enrolls student
        ↓
Generate secure password
        ↓
bcrypt.hash(password, 10)
        ↓
Store hash
        ↓
Return plain password once
```

The plain password is **never stored** and is not retrievable later.

---

# 🛡️ Error Handling

The backend uses reusable utilities such as:

```text
AppError
catchAsync
```

### `AppError`

Creates consistent application errors.

### `catchAsync`

Prevents repetitive `try/catch` blocks around asynchronous controllers.

This keeps controllers clean and makes error handling centralized.

---

# 🏛️ High-Level ERP Architecture

```text
                    React Frontend
                         │
                         ▼
                 Axios / API Calls
                         │
                         ▼
                Express REST API
                         │
          ┌──────────────┴──────────────┐
          │                             │
   verifyToken                     Zod Validation
          │                             │
          └──────────────┬──────────────┘
                         ▼
                    Controller
                         │
                         ▼
                      Service
                         │
                         ▼
                    Repository
                         │
                         ▼
                     MySQL
```

---

# 🌐 Deployment

```text
React Frontend
      ↓
   Vercel

Express Backend
      ↓
   Railway

MySQL Database
      ↓
   Railway
```

I have also worked through real deployment/debugging issues including:

* Environment variable configuration
* Vercel SPA routing
* Railway deployment configuration
* bcrypt hash mismatches
* Multi-tenant authorization bugs
* Client-supplied `schoolId` security issues

---

# 🎓 Project 2 — SRMS Connect

**SRMS Connect** is a centralized digital platform designed around the college ecosystem, bringing students, faculty, administration, and campus information into one system.

The goal is to move common college interactions from disconnected channels into a **structured, role-aware digital platform**.

### Core Direction

* 🔐 Secure authentication
* 👥 Role-based users
* 📢 Notices & announcements
* 🎓 Academic information
* 🧑‍🏫 Student–faculty interaction
* 📝 Posts / social-style campus updates
* ❤️ Likes & engagement
* 💬 1-to-1 communication
* 🤝 Mentorship
* 📊 Role-specific dashboards

---

# 🔐 SRMS Connect — Authentication Design

The authentication system follows the same security-first principles used in the ERP but is designed around the college ecosystem.

```text
User Registration / Login
          ↓
      Zod Validation
          ↓
      Find User
          ↓
   bcrypt Password Check
          ↓
       Generate JWT
          ↓
        Login
```

JWT provides the authenticated identity:

```js
{
    userId,
    email,
    role
}
```

Every protected request goes through authentication middleware:

```text
Request
   ↓
verifyToken
   ↓
JWT Verification
   ↓
req.user
   ↓
Role Middleware
   ↓
Controller
```

The frontend is never treated as the source of truth for identity or permissions.

---

# 👥 SRMS Connect — RBAC

Different college roles require different access levels.

```text
Admin
 ├── Manage users
 ├── Manage notices
 └── Manage platform data

Faculty
 ├── Academic interaction
 ├── Student-related features
 └── Content / communication

Student
 ├── View academic information
 ├── Campus interaction
 ├── Posts
 └── Mentorship / communication
```

The authorization layer is kept separate from controllers so new roles and permissions can be added without rewriting the entire application.

---

# 🧱 SRMS Connect — Modular Backend

The backend is designed feature-by-feature rather than keeping everything inside one large controller structure.

```text
src/
│
├── modules/
│   ├── auth/
│   ├── users/
│   ├── students/
│   ├── faculty/
│   ├── posts/
│   ├── likes/
│   ├── notices/
│   ├── mentorship/
│   └── chat/
│
├── middleware/
├── utils/
├── config/
└── app.js
```

Each module can follow:

```text
Routes
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Database
```

This makes the application easier to scale as new college features are added.

---

# 🧠 Engineering Principles I Follow

### Security First

Never trust sensitive identity or authorization data from the client.

### Separation of Concerns

Controllers should not contain business logic or raw SQL.

### Validation at the Boundary

Validate incoming data before business logic executes.

### Database Integrity

Use constraints and transactions where operations involve multiple records.

### Immutable History

Financial events such as payments should create history instead of destroying previous state.

### Reusable Utilities

Common functionality should be centralized instead of duplicated.

### Production Thinking

I actively debug issues involving:

* Authentication
* Authorization
* Database consistency
* Deployment
* Environment variables
* API security
* Multi-tenancy

---

# 🛠️ Tech Stack

| Category       | Technologies                                   |
| -------------- | ---------------------------------------------- |
| Frontend       | React.js, Tailwind CSS, Recharts, Axios        |
| Backend        | Node.js, Express.js                            |
| API            | REST API                                       |
| Database       | MySQL, MongoDB                                 |
| Authentication | JWT, bcrypt                                    |
| Validation     | Zod                                            |
| Architecture   | Controller-Service-Repository                  |
| Security       | RBAC, JWT-based tenant isolation               |
| Deployment     | Railway, Vercel                                |
| Tools          | Git, GitHub, Postman, VS Code, MySQL Workbench |

---

# 📂 Other Projects

### 📊 Result Analysis Tool

A web application for processing student results and generating performance analysis/reporting.

### 🧪 MERN Learning Repository

A continuously evolving repository containing practical work in:

```text
JavaScript
Node.js
Express.js
MongoDB
React
REST APIs
Authentication
Backend Architecture
```

The repository documents actual implementation and learning progress rather than only storing tutorial code.

---

# 📈 GitHub Activity

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=saifofficial0778-svg\&show_icons=true\&theme=default)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=saifofficial0778-svg\&layout=compact)

---

# 📫 Connect With Me

**LinkedIn:** [Mohd Saif](https://linkedin.com/in/mohd-saif-svg)

**GitHub:** [saifofficial0778-svg](https://github.com/saifofficial0778-svg)

---

## 💡 Currently Focused On

```text
Full Stack Development
        +
Backend Architecture
        +
DSA & Problem Solving
        +
Production-Grade Projects
```

I'm looking for opportunities where I can work on **real-world software systems**, contribute to backend/full-stack development, and continue growing as a software engineer.

---

### 🚀 Build. Debug. Learn. Ship.

*I don't just want to write code that works — I want to understand why it works, how it can fail, and how to build it better.*
