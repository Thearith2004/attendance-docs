# Data Flow Design (DFD)
## Online School Attendance Manager (MVP)

**Document Type:** Data Flow Diagram  
**Level:** 0 & 1  
**Status:** Ready for Review  

---

## 1. Purpose
This document describes **how data moves through the system** between users, processes, and external services.

---

## 2. DFD Level 0 – Context Diagram

[ Student ] ----+
[ Teacher ] ----+--> [ Attendance System ] --> [ Google APIs ]
[ Admin ] ------+ --> [ Email Service ]
|
v
[ PostgreSQL Database ]


---

## 3. DFD Level 1 – Core Processes

### 3.1 User Authentication Flow


User -> Login Request -> Backend
Backend -> Validate Credentials -> Database
Backend -> JWT Token -> User


---

### 3.2 Course Enrollment Flow


Student -> Enroll Course -> Backend
Backend -> Create Enrollment -> Database
Backend -> Create Payment Record -> Database
Backend -> Send Email -> Email Service


---

### 3.3 Session Scheduling Flow


Teacher -> Create Session -> Backend
Backend -> Google Calendar API -> Meet Link
Backend -> Store Session -> Database


---

### 3.4 Automatic Attendance Tracking


Scheduler -> Background Job
Background Job -> Google Meet API
Background Job -> Match Participants
Background Job -> Update Attendance -> Database


---

### 3.5 Manual Attendance Update


Teacher -> Edit Attendance -> Backend
Backend -> Validate Change
Backend -> Update Attendance -> Database
Backend -> Log Action -> Audit Logs


---

## 4. Notes
- All business rules live in backend
- Frontend only sends requests and displays results