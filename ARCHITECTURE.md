# 🏗️ Ansar Medresa Management System — Architecture & Documentation

> **Version:** 1.0.0  
> **Stack:** MERN (MongoDB, Express.js, React, Node.js)  
> **Authentication:** JWT (JSON Web Tokens)  
> **Bot Integration:** Telegram Bot for notifications  

---

## 1. Project Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React + Vite)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  Pages   │  │Components│  │ Context  │  │ Services    │ │
│  │ (Views)  │  │ (UI)     │  │ (State)  │  │ (API calls) │ │
│  └────┬─────┘  └──────────┘  └──────────┘  └──────┬──────┘ │
│       └─────────── React Router ───────────────────┘        │
│                    Axios HTTP (JWT in Header)                 │
└──────────────────────────┼──────────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                    BACKEND (Express.js)                       │
│  ┌──────────────────────▼──────────────────────────────────┐ │
│  │                    server.js                             │ │
│  │  • Middleware: CORS, JSON, Logger, AuditLog             │ │
│  │  • Route Mounting (23 resource routes)                 │ │
│  │  • Global Error Handler                                │ │
│  └──────────────────────┬──────────────────────────────────┘ │
│     ┌────────────────────┼────────────────────┐              │
│     ▼                    ▼                    ▼              │
│ ┌─────────┐       ┌──────────┐         ┌─────────┐         │
│ │ Routes  │──────▶│Controllers│────────▶│ Models  │         │
│ │(express)│       │ (Logic)   │         │(Mongoose│         │
│ └─────────┘       └──────────┘         │ Schemas)│         │
│                                          └────┬────┘         │
│                           ┌──────────┐        │              │
│                           │Middleware│        │              │
│                           │• auth.js │        │              │
│                           │• logger  │        │              │
│                           │• auditLog│        │              │
│                           └──────────┘        │              │
│                                                ▼              │
│ ┌──────────────┐                      ┌──────────────┐      │
│ │  Telegram    │                      │   MongoDB    │      │
│ │  Bot Service │                      │  (Mongoose)  │      │
│ └──────────────┘                      └──────────────┘      │
└──────────────────────────────────────────────────────────────┘
```

### How the Layers Communicate

1. **Frontend → Backend (API Layer)** — React Pages use Axios with JWT tokens attached via interceptor
2. **Backend (Express Router) → Controller** — Routes call controllers with auth middleware
3. **Controller → MongoDB (Database)** — Controllers use Mongoose models
4. **Notifications (Telegram Bot)** — Real-time parent notifications after attendance marking

---

## 2. Folder Structure

### Backend (`/backend`)
```
backend/
├── server.js              # Entry point
├── seed.js                # Database seeder
├── .env                   # Environment variables
├── config/                # Configuration files
├── models/                # 19+ Mongoose schemas
├── controllers/           # 22 controller files
├── routes/                # 23 route files
├── middleware/             # auth.js, logger.js, auditLog.js
├── services/              # telegramBot.js
├── utils/                 # asyncHandler.js
└── uploads/               # Profile images
```

### Frontend (`/frontend`)
```
frontend/
├── index.html
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx            # Route definitions
│   ├── services/api.js    # Axios + all API functions
│   ├── context/           # AuthContext, AppContext, ThemeContext
│   ├── components/        # Layout, ProtectedRoute, Navbar
│   └── pages/             # 30+ page components
```

---

## 3. Data Flow Walkthroughs

### Creating a Student (Admin/Teacher)
```
UI Form → api.js (POST /api/students) → Vite proxy → server.js middleware
→ studentRoutes.js → protect + restrictTo("admin","teacher")
→ studentController.createStudent() → Student.create() → MongoDB
→ Response back to UI
```

### Marking Attendance
```
Attendance.jsx → markAttendance() → POST /api/attendance
→ protect + restrictTo("admin","teacher")
→ attendanceController.markAttendance() → Upsert records
→ notifyParents() via Telegram bot → NotificationLog
→ Response with inserted/updated/errors counts
```

### Student Self-Registration
```
Public form → selfRegisterStudent() → POST /api/students/register
→ No auth middleware → studentController.selfRegister()
→ Creates Student record + User account (role: "student")
→ Generates JWT → Returns token + user + student data
```

---

## 4. Key Features

- **JWT Authentication** — Token generation, localStorage storage, Axios interceptor, protect middleware
- **User Roles** — Admin (full), Teacher (students/attendance/grades), Student (exams/results), Parent (view + Telegram)
- **Database Schemas** — 19+ models including User, Student, Teacher, Parent, Attendance, Exam, Grade, etc.
- **Telegram Bot** — Real-time attendance notifications to parents
- **Audit Trail** — Auto-logging of all mutations
- **API Routes** — 23 resource groups under `/api`

---

*Document generated from codebase analysis — reflects the current state of the project.*