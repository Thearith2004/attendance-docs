# Online School Attendance Manager – Use Case Document (MVP)

**Version:** 1.0  
**Status:** Pre-Development / Review  
**Actors:** Admin, Teacher, Student  

---

## 1. Actors

| Actor | Description |
|-------|------------|
| Admin | Manages users, sets payment models, views all courses and payments |
| Teacher | Creates courses, schedules Google Meet sessions, manages attendance |
| Student | Views courses, enrolls, checks attendance & payment history |

---

## 2. Use Cases – Admin

### UC-A1: Activate / Deactivate Users
- **Actor:** Admin  
- **Description:** Activate or deactivate user accounts.  
- **Preconditions:** User account exists.  
- **Main Flow:**
  1. Admin views user list.
  2. Selects user account.
  3. Activates or deactivates account.
  4. System sends notification to user.  
- **Postconditions:** User account status updated.

### UC-A2: Set Payment Model & Pricing
- **Actor:** Admin  
- **Description:** Set course payment model and price.  
- **Preconditions:** Course exists.  
- **Main Flow:**
  1. Admin selects course.
  2. Sets payment model (per course / monthly subscription).
  3. Sets price.
  4. Publishes course if ready.  
- **Postconditions:** Course payment configuration saved.

### UC-A3: View All Courses / Users / Payments
- **Actor:** Admin  
- **Description:** View system-wide courses, users, and payment records.  
- **Preconditions:** Admin logged in.  
- **Main Flow:** Admin navigates to dashboard → views lists.  
- **Postconditions:** Data displayed correctly.

---

## 3. Use Cases – Teacher

### UC-T1: Create Course
- **Actor:** Teacher  
- **Description:** Create a new course.  
- **Preconditions:** Teacher is logged in.  
- **Main Flow:**
  1. Enter course title, description, schedule.
  2. System validates input.
  3. System creates course (unpublished by default).  
- **Postconditions:** Course exists in the system.

### UC-T2: Edit / Delete Course
- **Actor:** Teacher  
- **Description:** Edit or delete own course.  
- **Preconditions:** Course exists and belongs to teacher.  
- **Main Flow:**
  - **Edit:** Teacher modifies course → system validates → updates course → notifies students if schedule changed.
  - **Delete:** Teacher requests delete → system confirms → soft deletes course.  
- **Postconditions:** Course updated or soft-deleted.

### UC-T3: Schedule Google Meet Session
- **Actor:** Teacher  
- **Description:** Schedule online session for course.  
- **Preconditions:** Course exists.  
- **Main Flow:**
  1. Enter session details (date, time, duration, title).
  2. System creates Google Calendar event → generates Meet link.
  3. System stores session and notifies students.  
- **Postconditions:** Session scheduled.

### UC-T4: View / Edit Attendance
- **Actor:** Teacher  
- **Description:** Monitor and manually update student attendance.  
- **Preconditions:** Session exists.  
- **Main Flow:**
  1. View real-time attendance dashboard.
  2. Edit student attendance status if needed (present, absent, excused).  
- **Postconditions:** Attendance records updated; audit log created.

---

## 4. Use Cases – Student

### UC-S1: Register / Login
- **Actor:** Student  
- **Description:** Register account and login to system.  
- **Preconditions:** None for registration; account exists for login.  
- **Main Flow:**
  1. Register with email and password → system creates inactive account.
  2. Admin activates account.
  3. Student logs in with credentials.  
- **Postconditions:** Student authenticated.

### UC-S2: View Available Courses
- **Actor:** Student  
- **Description:** Browse published courses.  
- **Preconditions:** Logged in.  
- **Main Flow:** View course list → filter/search → view course details.  
- **Postconditions:** Course info displayed.

### UC-S3: Enroll in Course
- **Actor:** Student  
- **Description:** Enroll in published course.  
- **Preconditions:** Course is published; student not already enrolled.  
- **Main Flow:**
  1. Click “Enroll” → system creates enrollment record.
  2. System generates payment record (pending).
  3. System sends confirmation email.  
- **Postconditions:** Student enrolled; payment record created.

### UC-S4: View Attendance / Payment History
- **Actor:** Student  
- **Description:** Check own attendance and payment records.  
- **Preconditions:** Student enrolled in courses.  
- **Main Flow:** Request history → system displays records → filter by course/date.  
- **Postconditions:** Student sees accurate history.

---

## 5. Notes
- Sequence diagrams exist for **complex features** (attendance tracking, session scheduling, enrollment).  
- Simple CRUD features (course CRUD, view lists) do not need sequence diagrams.  
- This document **covers all MVP actors and their interactions**.

---

**End of Use Case Document**
