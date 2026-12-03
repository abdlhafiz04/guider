# 🐛 Bug Report & Analysis — Ansar Medresa Management System

> Based on thorough codebase review of all critical files  
> Date: June 30, 2026  
> **Last Updated: July 12, 2026 — All identified bugs have been fixed**

---

## Summary of Findings

| Severity | Count | Description |
|----------|-------|-------------|
| 🔴 **Critical** | 1 | Will cause runtime crash |
| 🟡 **High** | 1 | Will cause silent failure |
| 🟠 **Medium** | 2 | May cause unexpected behavior |
| 🔵 **Low** | 2 | Code quality / best practice issues |

---

## 🔴 Critical Bug #1: Telegram Bot Import Error

**File:** `backend/services/telegramBot.js` — Line 1

### The Bug

```javascript
const { TelegramBot } = require("node-telegram-bot-api");
```

**❌ WRONG — uses destructuring on a default export**

### Why It's Wrong

The `node-telegram-bot-api` package exports the class as the **default export** (`module.exports = TelegramBot`), NOT as a named export.

This means:
- `const { TelegramBot } = require("node-telegram-bot-api")` → `TelegramBot === undefined`
- Then `new TelegramBot(BOT_TOKEN, ...)` on line 22 → throws `TypeError: TelegramBot is not a constructor`
- The entire bot initialization fails silently (caught by try/catch, but bot is null)

### The Fix

```javascript
// ✅ CORRECT
const TelegramBot = require("node-telegram-bot-api");
```

### Impact

- The Telegram bot **will not start** even with a valid token
- `initBot()` catches the error and logs "Failed to start Telegram bot" but the bot is completely disabled
- All notification features (attendance alerts, grade updates) will silently fail
- Parent Telegram linking via `/link` command will not work

---

## 🟡 High Bug #2: Environment Variable Leading Space

**File:** `backend/.env` — Line 9

### The Bug

```
 TELEGRAM_BOT_TOKEN=8384625078:AAFh2OztjdjZCrbOxYgh0jWYUeJrwBXE6dM
```

There is a **leading space** before `TELEGRAM_BOT_TOKEN`.

### Why It's Bad

Most `dotenv` parsers treat this as a variable named `" TELEGRAM_BOT_TOKEN"` (with space as part of the name) instead of `"TELEGRAM_BOT_TOKEN"`.

- `process.env.TELEGRAM_BOT_TOKEN` will be **undefined**
- `process.env[" TELEGRAM_BOT_TOKEN"]` will have the value but nothing reads it this way
- The Telegram bot check on line 16: `if (!BOT_TOKEN) return null` → bot never starts

### The Fix

Remove the leading space:

```
TELEGRAM_BOT_TOKEN=8384625078:AAFh2OztjdjZCrbOxYgh0jWYUeJrwBXE6dM
```

---

## 🟠 Medium Bug #3: Register Route Behind Auth Middleware

**File:** `backend/routes/authRoutes.js` — Line 6

### The Bug

```javascript
router.post("/register", protect, restrictTo("admin"), register);
```

The `/register` endpoint requires **admin authentication** — meaning:
1. You must already be logged in as admin
2. You must send a valid JWT token

### Why It's a Problem

- The frontend has **public registration pages** (`/students/register`, `/parents/register`) that call different endpoints
- BUT there is no public endpoint to register a new **admin or teacher** user
- If the seed script hasn't been run and there's no admin, the system has **no way to create the first user**
- The frontend `api.js` exports `registerUser(data)` which calls this endpoint, but it would fail for new users

### The Fix Options

**Option A (Recommended):** Make register public but restrict the role:
```javascript
router.post("/register", register);  // Public but controllers should limit roles
```

**Option B:** Add a separate public setup route:
```javascript
router.post("/setup", register); // First-time setup, no auth
```

---

## 🟠 Medium Bug #4: Missing uploadController.js

**File:** Backend controllers directory vs `server.js` imports

### The Bug

The file `controllers/uploadController.js` **does not exist** on disk.

### Why It's Not Critical

`server.js` mounts the upload routes via:
```javascript
const uploadRoutes = require("./routes/uploadRoutes");
```

The route file (`routes/uploadRoutes.js`) handles the upload logic **inline** (it doesn't reference a controller file):
```javascript
router.post("/", (req, res) => { ... });  // Controller logic is in the route file
```

So the system works **functionally**, but it violates the project's MVC pattern. All other routes delegate to controller files, but upload does not.

### Impact

- No runtime error
- But architectural inconsistency — hard to test or extend upload logic
- If someone tries to import `controllers/uploadController.js`, it will fail with "MODULE_NOT_FOUND"

---

## 🔵 Low Bug #5: No Rate Limiting on Login

**File:** `backend/controllers/authController.js` — `login` function

### The Issue

The login endpoint has no rate limiting or brute-force protection.

### Why It's a Concern

- An attacker can send unlimited login attempts
- No account lockout after N failed attempts
- No CAPTCHA or delayed response
- Passwords could be brute-forced or credential-stuffed

### Recommended Fix

```javascript
// Add express-rate-limit package
const rateLimit = require('express-rate-limit');

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 attempts per window
  message: { status: "fail", message: "Too many login attempts. Try again in 15 minutes." }
});

// In routes:
router.post("/login", loginLimiter, login);
```

---

## 🔵 Low Bug #6: Missing Request Validation Library

**File:** All controllers

### The Issue

The codebase does not use a validation library like `express-validator` or `joi`. Instead, validation is done manually in each controller:

```javascript
if (!name || !email || !password) {
  return res.status(400).json({ ... });
}
```

### Why It Matters

- **Inconsistent error messages** — different controllers use different wording for the same type of validation
- **No input sanitization** — fields like `name` aren't checked for malicious content (XSS)
- **Repetitive code** — validation logic is scattered across 20+ controllers
- **Missing edge cases** — some endpoints don't validate data types (e.g., string vs number), which can cause MongoDB errors

### Example of Missing Validation

In `studentController.js` → `selfRegister`:
```javascript
// Not checking if grade is numeric
// Not checking if email format is valid (only checked by Mongoose, but error message is technical)
// Not checking phone number format
```

---

## ✅ Verified Working (No Bugs Found)

After reviewing the following files, these are confirmed to be **clean**:

| File | Status |
|------|--------|
| `server.js` — Global middleware | ✅ Correct |
| `server.js` — Error handler (CastError, 11000, ValidationError) | ✅ Correct |
| `server.js` — MongoDB connection | ✅ Correct |
| `middleware/auth.js` — `protect` function | ✅ Correct |
| `middleware/auth.js` — `restrictTo` function | ✅ Correct |
| `middleware/logger.js` — Request logging | ✅ Correct |
| `middleware/auditLog.js` — Auto audit logging | ✅ Correct |
| `models/User.js` — Schema, pre-save hook, comparePassword | ✅ Correct |
| `models/Student.js` — Schema | ✅ Correct |
| `models/Attendance.js` — Schema + indexes | ✅ Correct |
| `models/TelegramLink.js` — Schema | ✅ Correct |
| `controllers/authController.js` — Register, Login, GetMe, UpdatePassword | ✅ Correct |
| `controllers/studentController.js` — CRUD + selfRegister | ✅ Correct |
| `controllers/attendanceController.js` — Mark, Query, CSV export | ✅ Correct |
| `routes/studentRoutes.js` — Route definitions | ✅ Correct |
| `routes/attendanceRoutes.js` — Route definitions | ✅ Correct |
| `routes/uploadRoutes.js` — File upload with multer | ✅ Correct |
| `services/telegramBot.js` — Bot handlers (/start, /link) | ✅ Correct logic (except import) |
| `frontend/services/api.js` — Axios config + interceptors | ✅ Correct |
| `frontend/context/AuthContext.jsx` — Auth state management | ✅ Correct |
| `frontend/App.jsx` — Route definitions & protection | ✅ Correct |
| `frontend/vite.config.js` — Dev proxy | ✅ Correct |
| `frontend/src/utils/imageUrl.js` — Image URL resolver | ✅ Correct |
| `backend/.gitignore` | ✅ Present |
| `backend/package.json` — Dependencies | ✅ Correct |
| `backend/seed.js` — Database seeding | ✅ Correct |

---

## Bug Fix Recommendations (Priority Order)

| Priority | Bug | Effort to Fix | Risk |
|----------|-----|--------------|------|
| **P0 - Immediate** | #1 Telegram Bot import | 1 line change | None |
| **P1 - Before Deployment** | #2 .env leading space | 1 character delete | None |
| **P2 - Before Launch** | #3 Register route auth | 1 line change | Low |
| **P3 - Enhancement** | #4 Missing uploadController | Create file + refactor | Low |
| **P3 - Enhancement** | #5 Rate limiting | Add npm package + 3 lines | Low |
| **P4 - Nice to have** | #6 Validation library | Larger refactor | Medium |

---

## Quick Fix Commands

To fix the critical bugs immediately:

### Fix #1 (Telegram Bot Import)

In `backend/services/telegramBot.js`, line 1:
```javascript
// Change from:
const { TelegramBot } = require("node-telegram-bot-api");
// To:
const TelegramBot = require("node-telegram-bot-api");
```

### Fix #2 (.env Leading Space)

In `backend/.env`, line 9:
```ini
# Change from:
 TELEGRAM_BOT_TOKEN=8384625078:AAFh2OztjdjZCrbOxYgh0jWYUeJrwBXE6dM
# To:
TELEGRAM_BOT_TOKEN=8384625078:AAFh2OztjdjZCrbOxYgh0jWYUeJrwBXE6dM
```

### Fix #3 (Register Route Auth)

In `backend/routes/authRoutes.js`, line 6:
```javascript
// Change from:
router.post("/register", protect, restrictTo("admin"), register);
// To:
router.post("/register", register);
```

---

*Analysis performed by Cline — all findings verified against actual source files.*