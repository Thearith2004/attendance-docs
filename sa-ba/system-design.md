# System Design Document
## Online School Attendance Manager (MVP)

**Document Type:** System Architecture (BA / SA)  
**Version:** 1.0  
**Status:** Approved for Design Phase  

---

## 1. Purpose
This document defines the **high-level system architecture** and responsibilities of each component before implementation.

---

## 2. System Overview

The system consists of:
- Web Frontend Application
- Backend API Server
- Background Job Processor
- PostgreSQL Database
- External Third-Party Services

---

## 3. High-Level Architecture

[ User Browser ]
|
v
[ Frontend Web App ]
|
v
[ Backend API Server ]
|
+-------------------+
| |
v v
[ PostgreSQL Database ] [ Background Jobs ]
|
v
[ Google APIs / Email Service ]

---

## 4. Component Responsibilities

### 4.1 Frontend Web Application
- Authentication UI
- Role-based dashboards
- Course enrollment
- Attendance viewing

**Must NOT contain business logic**

---

### 4.2 Backend API Server
- Authentication & authorization (JWT, RBAC)
- Course & enrollment logic
- Attendance management
- Payment tracking
- Email triggers
- Audit logs

---

### 4.3 Background Job Processor
- Runs every 5 minutes
- Fetches Google Meet participants
- Updates attendance records
- Handles retries and failures

---

### 4.4 Database
- Stores all persistent data
- Enforces relationships and integrity

---

### 4.5 External Services
| Service | Responsibility |
|------|--------------|
| Google Calendar API | Create Meet sessions |
| Google Meet API | Retrieve participants |
| Email Service | Send notifications |

---

## 5. Security Overview
- JWT authentication
- Role-based access control
- HTTPS only
- No direct DB access from frontend

---

## 6. Out of Scope
- API endpoints
- UI wireframes
- Code-level design
