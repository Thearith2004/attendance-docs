# MVP Requirements Document

**Online School Attendance Manager - MVP Phase**

**Version:** 1.0  
**Date:** 2024  
**For:** Development Team Training  
**Status:** Ready for Development

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [MVP Scope](#2-mvp-scope)
3. [User Roles](#3-user-roles)
4. [Feature Requirements](#4-feature-requirements)
5. [Acceptance Criteria](#5-acceptance-criteria)
6. [Technical Requirements](#6-technical-requirements)
7. [Out of Scope (Phase 2)](#7-out-of-scope-phase-2)

---

## 1. Project Overview

### Business Problem

Currently, teachers manually track student attendance in Google Meet sessions by:

- Manually counting students present
- Recording attendance in Excel files
- Spending 15-30 minutes per session
- Having scattered data across multiple files
- High error rate (~70-80% accuracy)

### Solution

Build a system that automatically tracks attendance from Google Meet sessions, reducing manual work to near-zero and achieving 95%+ accuracy.

### MVP Goal

Deliver a functional system that enables the complete attendance tracking workflow end-to-end:

1. Teachers create courses
2. Students enroll in courses
3. Teachers schedule Google Meet sessions
4. System automatically tracks attendance
5. Teachers can view and edit attendance
6. Students can view their attendance history

---

## 2. MVP Scope

### What's Included in MVP

1. User Authentication (Email/Password only)
2. Course Management (Create, Edit, Delete, Enroll)
3. Google Meet Session Scheduling
4. Automatic Attendance Tracking
5. Manual Attendance Editing
6. Basic Payment Tracking (Manual only)
7. Basic Email Notifications (Critical events only)
8. Student Attendance History Viewing

### What's NOT in MVP (Phase 2)

- Google OAuth login
- Payment gateway integration (Stripe)
- SMS/Push notifications
- Automated session reminders
- Automated payment reminders
- Automated report generation
- Appeal management workflow
- Advanced caching and monitoring

---

## 3. User Roles

### 1. Administrator (Admin)

**Responsibilities:**

- Activate/deactivate user accounts
- Set payment models for courses (per course or monthly subscription)
- Set course pricing
- View all courses and users

**Permissions:**

- Full access to user management
- Can configure payment models and pricing
- Can view all data

### 2. Teacher

**Responsibilities:**

- Create and manage courses
- Schedule Google Meet sessions
- View and edit attendance
- Send notifications to students

**Permissions:**

- Can create/edit/delete own courses
- Can schedule sessions for own courses
- Can view/edit attendance for own courses
- Can send notifications to enrolled students

### 3. Student

**Responsibilities:**

- View available courses
- Enroll in courses
- View own attendance history
- View own payment history

**Permissions:**

- Can view published courses
- Can enroll in courses
- Can view own attendance and payment data only

---

## 4. Feature Requirements

### Feature 1: User Authentication & Authorization

#### FR-1.1: User Registration

**Description:** New users can register with email and password.

**Requirements:**

- User enters: email, password, confirm password, role (Student or Teacher)
- System validates:
  - Email format (valid email format)
  - Email uniqueness (not already registered)
  - Password strength (minimum 8 characters, at least one uppercase, one lowercase, one number)
  - Password match (password and confirm password must match)
- System creates account with inactive status
- System sends activation email to user
- Admin must activate account before user can login

**Acceptance Criteria:**

- ☐ User can register with valid email and strong password
- ☐ System rejects duplicate email registration
- ☐ System rejects weak passwords
- ☐ Account created with inactive status
- ☐ Activation email sent to user

#### FR-1.2: User Login

**Description:** Users can login with email and password.

**Requirements:**

- User enters: email and password
- System validates credentials
- System checks account status (must be active)
- System generates JWT token upon successful login
- System redirects user to role-specific dashboard:
  - Admin → Admin Dashboard
  - Teacher → Teacher Dashboard
  - Student → Student Dashboard

**Acceptance Criteria:**

- ☑ User can login with correct credentials
- ☑ System rejects incorrect credentials
- ☑ System rejects login for inactive accounts
- ☑ JWT token generated and stored
- ☑ User redirected to correct dashboard

#### FR-1.3: Password Reset

**Description:** Users can reset forgotten passwords.

**Requirements:**

- User requests password reset with email
- System generates password reset token (expires in 24 hours)
- System sends reset email with token link
- User clicks link and enters new password
- System validates new password strength
- System updates password and invalidates token

**Acceptance Criteria:**

- ☑ User can request password reset
- ☑ Reset email sent to user
- ☑ User can set new password with valid token
- ☑ System rejects expired or invalid tokens
- ☑ User can login with new password

#### FR-1.4: Account Management (Admin)

**Description:** Admin can activate/deactivate user accounts.

**Requirements:**

- Admin can view list of all users
- Admin can search users by email or name
- Admin can activate inactive accounts
- Admin can deactivate active accounts
- System sends notification to user about status change
- System invalidates active sessions when account deactivated

**Acceptance Criteria:**

- ☑ Admin can view all users
- ☑ Admin can activate user accounts
- ☑ Admin can deactivate user accounts
- ☑ User notified of status change
- ☑ Deactivated users cannot login

---

### Feature 2: Course Management

#### FR-2.1: Create Course (Teacher)

**Description:** Teachers can create new courses.

**Requirements:**

- Teacher enters:
  - Course title (3-100 characters)
  - Course description (10-1000 characters)
  - Course schedule (JSON format with days and times)
- System validates input
- System creates course with:
  - Default payment model: "per_course"
  - Default price: 0
  - Publication status: "unpublished"
- Admin must set payment model and price before course is published

**Acceptance Criteria:**

- ☑ Teacher can create course with valid data
- ☑ System validates course title and description length
- ☑ Course created with default settings
- ☑ Course not published until admin configures payment

#### FR-2.2: Edit Course (Teacher)

**Description:** Teachers can edit their own courses.

**Requirements:**

- Teacher can modify: title, description, schedule
- System validates updated data
- If schedule changes, system notifies enrolled students
- System creates audit log entry

**Acceptance Criteria:**

- ☑ Teacher can edit own courses
- ☑ System validates updated data
- ☑ Enrolled students notified of schedule changes
- ☑ Audit log created

#### FR-2.3: Delete Course (Teacher)

**Description:** Teachers can delete their own courses.

**Requirements:**

- Teacher can delete own courses
- System displays confirmation dialog
- System soft-deletes course (marks as deleted, keeps data)
- System prevents new enrollments
- Note: Attendance records handling needs clarification

**Acceptance Criteria:**

- ☑ Teacher can delete own courses
- ☑ Confirmation required before deletion
- ☑ Course marked as deleted
- ☑ No new enrollments allowed

#### FR-2.4: Set Payment Model & Pricing (Admin)

**Description:** Admin sets payment model and pricing for courses.

**Requirements:**

- Admin can set payment model: "per_course" or "monthly_subscription"
- Admin can set course price (positive number)
- Admin can publish/unpublish courses
- Only published courses are visible to students

**Acceptance Criteria:**

- ☐ Admin can set payment model
- ☐ Admin can set course price
- ☐ Admin can publish/unpublish courses
- ☐ Only published courses visible to students

#### FR-2.5: View Available Courses (Student)

**Description:** Students can view published courses.

**Requirements:**

- Student sees list of published courses
- Each course shows: title, description, teacher name, price, payment model
- Student can filter/search courses
- Student can view course details

**Acceptance Criteria:**

- ☐ Student can view published courses
- ☐ Course information displayed correctly
- ☐ Student can search/filter courses

#### FR-2.6: Enroll in Course (Student)

**Description:** Students can enroll in published courses.

**Requirements:**

- Student clicks "Enroll" on a course
- System checks if student already enrolled
- System creates enrollment record
- System creates payment record with:
  - Status: "pending"
  - Amount: course price
  - Due date: calculated based on payment model
- System sends enrollment confirmation email

**Acceptance Criteria:**

- ☐ Student can enroll in published courses
- ☐ System prevents duplicate enrollment
- ☐ Enrollment record created
- ☐ Payment record created with pending status
- ☐ Confirmation email sent

---

### Feature 3: Google Meet Session Scheduling

#### FR-3.1: Schedule Session (Teacher)

**Description:** Teachers can schedule Google Meet sessions for their courses.

**Requirements:**

- Teacher selects a course
- Teacher enters:
  - Session date and time
  - Session duration
  - Session title/description
- System creates Google Calendar event via Google Calendar API
- System generates Google Meet link
- System stores session record with:
  - Course ID
  - Session date/time
  - Google Meet link
  - Calendar event ID
  - Status: "scheduled"
- System sends notification to enrolled students (if configured)

**Acceptance Criteria:**

- ☑ Teacher can schedule session for own courses
- ☑ Google Calendar event created
- ☑ Google Meet link generated
- ☑ Session record stored
- ☑ Students notified (if configured)

#### FR-3.2: View Scheduled Sessions (Teacher)

**Description:** Teachers can view all scheduled sessions for their courses.

**Requirements:**

- Teacher views sessions list
- System displays:
  - Course name
  - Session date and time
  - Session status (scheduled/active/completed)
  - Google Meet link
- Teacher can filter by course or date range
- Teacher can view session details

**Acceptance Criteria:**

- ☑ Teacher can view scheduled sessions
- ☑ Session information displayed correctly
- ☑ Filtering by course works
- ☑ Filtering by date range works

---

### Feature 4: Automatic Attendance Tracking

#### FR-4.1: Background Job for Attendance Tracking

**Description:** System automatically tracks attendance from Google Meet sessions.

**Requirements:**

- Background job runs every 5 minutes
- Job queries Google Meet Participants API for active sessions
- For each active session:
  - System retrieves participant list
  - System matches participants to enrolled students (by email)
  - System creates/updates attendance records:
    - Status: "present" if participant found
    - Join time: first time participant detected
    - Leave time: last time participant detected
- System updates session status to "active" when session starts
- System updates session status to "completed" when session ends

**Acceptance Criteria:**

- ☑ Background job runs every 5 minutes
- ☑ System retrieves participant data from Google Meet API
- ☑ Attendance records created/updated automatically
- ☑ Session status updated correctly

#### FR-4.2: Real-time Attendance Dashboard (Teacher)

**Description:** Teachers can view real-time attendance during active sessions.

**Requirements:**

- Teacher views attendance dashboard for active session
- System displays:
  - List of enrolled students
  - Attendance status (present/absent)
  - Join time and leave time (if present)
  - Last updated timestamp
- Dashboard refreshes every 30 seconds
- Teacher can see attendance percentage

**Acceptance Criteria:**

- ☑ Teacher can view real-time attendance
- ☑ Attendance data updates every 30 seconds
- ☑ Attendance percentage calculated correctly

#### FR-4.3: Handle API Failures

**Description:** System handles Google Meet API failures gracefully.

**Requirements:**

- If Google Meet API is unavailable:
  - System marks attendance as "pending" for manual review
  - System notifies teacher
  - System allows teacher to mark attendance manually
- System retries API calls with exponential backoff

**Acceptance Criteria:**

- ☑ System handles API unavailability
- ☑ Attendance marked as pending
- ☑ Teacher notified
- ☑ Manual attendance option available

---

### Feature 5: Manual Attendance Management

#### FR-5.1: Edit Attendance (Teacher)

**Description:** Teachers can manually edit attendance records.

**Requirements:**

- Teacher views attendance list for a session
- Teacher selects student attendance record
- Teacher can update status: present, absent, excused
- If status is "excused", teacher must provide reason (10-500 characters)
- System validates the change
- System updates attendance record
- System creates audit log entry (user_id, old_status, new_status, reason, timestamp)
- System sends notification to student (if configured)

**Acceptance Criteria:**

- ☑ Teacher can edit attendance records
- ☑ System validates status and reason
- ☑ Attendance record updated
- ☑ Audit log entry created
- ☑ Student notified (if configured)

#### FR-5.2: View Attendance History (Student)

**Description:** Students can view their own attendance history.

**Requirements:**

- Student views attendance history page
- System displays attendance records for all enrolled courses
- Each record shows:
  - Course name
  - Session date and time
  - Attendance status
  - Join time and leave time
- Attendance percentage per course
- Student can filter by course or date range

**Acceptance Criteria:**

- ☑ Student can view attendance history
- ☑ Attendance data displayed correctly
- ☑ Filtering by course works
- ☑ Filtering by date range works

---

### Feature 6: Basic Payment Tracking

#### FR-6.1: Payment Record Creation

**Description:** System creates payment records when students enroll.

**Requirements:**

- When student enrolls in course:
  - System creates payment record
  - Status: "pending"
  - Amount: course price
  - Due date: calculated based on payment model
    - Per course: 7 days from enrollment
    - Monthly subscription: End of current month

**Acceptance Criteria:**

- ☑ Payment record created on enrollment
- ☑ Payment status set to pending
- ☑ Due date calculated correctly

#### FR-6.2: Payment Status Management

**Description:** Admin can manually update payment status.

**Requirements:**

- Admin can view all payment records
- Admin can update payment status: pending, paid, overdue
- Admin can set payment date when marking as paid
- System updates payment record
- System creates audit log entry

**Acceptance Criteria:**

- ☑ Admin can view payment records
- ☑ Admin can update payment status
- ☑ Payment record updated
- ☑ Audit log created

#### FR-6.3: View Payment History (Student)

**Description:** Students can view their payment history.

**Requirements:**

- Student views payment history page
- System displays:
  - Course name
  - Amount
  - Status (pending/paid/overdue)
  - Due date
  - Payment date (if paid)
- Student can filter by status

**Acceptance Criteria:**

- ☑ Student can view payment history
- ☑ Payment information displayed correctly
- ☑ Filtering by status works

---

### Feature 7: Basic Email Notifications

#### FR-7.1: Enrollment Confirmation Email

**Description:** System sends email when student enrolls in course.

**Requirements:**

- When student enrolls:
  - System sends email to student
  - Email includes: course name, enrollment date, payment information
  - Email delivery status tracked

**Acceptance Criteria:**

- ☑ Email sent on enrollment
- ☑ Email contains correct information
- ☑ Delivery status tracked

#### FR-7.2: Password Reset Email

**Description:** System sends email for password reset.

**Requirements:**

- When user requests password reset:
  - System sends email with reset link
  - Reset link contains token
  - Token expires in 24 hours

**Acceptance Criteria:**

- ☑ Email sent with reset link
- ☑ Reset link contains valid token
- ☑ Token expires correctly

#### FR-7.3: Schedule Change Notification

**Description:** System sends email when course schedule changes.

**Requirements:**

- When teacher edits course schedule:
  - System sends email to all enrolled students
  - Email includes: course name, old schedule, new schedule

**Acceptance Criteria:**

- ☑ Email sent to enrolled students
- ☑ Email contains schedule change details

---

## 5. Acceptance Criteria Summary

### MVP Success Criteria

The MVP is considered complete when:

1. ☑ User can register and login with email/password
2. ☑ Admin can activate/deactivate user accounts
3. ☑ Teacher can create courses with title, description, schedule
4. ☑ Admin can set payment model and pricing for courses
5. ☑ Student can view and enroll in published courses
6. ☑ Teacher can schedule Google Meet sessions and system creates Meet links
7. ☑ System automatically tracks attendance from Google Meet API
8. ☑ Teacher can view real-time attendance during active sessions
9. ☑ Teacher can manually edit attendance with reasons
10. ☑ Student can view attendance history for enrolled courses
11. ☐ System creates payment records on enrollment
12. ☐ Admin can manually update payment status
13. ☐ Student can view payment history
14. ☑ System sends email notifications for enrollment and password reset
15. ☑ System handles errors gracefully (API failures, validation errors)

---

## 6. Technical Requirements

### Database

- PostgreSQL for all data storage
- Tables needed:
  - users
  - courses
  - enrollments
  - sessions
  - attendance
  - payments
  - notifications
  - audit_logs

### Authentication

- JWT tokens for session management
- bcrypt for password hashing (minimum 10 rounds)
- Token expiration: 24 hours
- Refresh token mechanism

### API Integration

- Google Calendar API: Create calendar events and Meet links
- Google Meet Participants API: Retrieve participant data
- Email Service API: Send emails (SendGrid or similar)

### Background Jobs

- Job scheduler for attendance tracking (every 5 minutes)
- Job retry mechanism with exponential backoff
- Job failure notification

### Security

- Password hashing with bcrypt
- JWT token-based authentication
- Role-based access control (RBAC)
- Input validation and sanitization
- HTTPS for all communications

### Performance

- API response time: <= 500ms for standard queries
- Real-time dashboard refresh: every 30 seconds
- Background job execution: every 5 minutes

### Error Handling

- Graceful handling of API failures
- User-friendly error messages
- Error logging for debugging
- Fallback mechanisms (manual attendance when API fails)

---

## 7. Out of Scope (Phase 2)

The following features are NOT included in MVP and will be implemented in Phase 2:

1. ☐ Google OAuth login
2. ☐ Payment gateway integration (Stripe)
3. ☐ Automated payment processing
4. ☐ SMS notifications
5. ☐ Push notifications
6. ☐ Automated session reminders
7. ☐ Automated payment reminders
8. ☐ Automated report generation (weekly/monthly/semester)
9. ☐ Report export (CSV/PDF)
10. ☐ Dashboard with charts and analytics
11. ☐ Appeal management workflow
12. ☐ Advanced caching (Redis)
13. ☐ Advanced monitoring and alerting
14. ☐ Calendar event synchronization (webhooks)
15. ☐ Advanced attendance accuracy optimization

---

## Development Guidelines

### Code Quality

- Write clean, readable code
- Follow language-specific best practices
- Add comments for complex logic
- Use meaningful variable and function names

### Testing

- Write unit tests for business logic
- Write integration tests for API endpoints
- Test error handling scenarios
- Test edge cases (empty data, invalid input, etc.)

### Documentation

- Document API endpoints
- Document database schema
- Document environment setup
- Document deployment process

### Git Workflow

- Use feature branches
- Write clear commit messages
- Create pull requests for code review
- Keep main branch stable

---

## Questions & Clarifications

If you have questions during development, refer to:

- Development Clarification Log: `docs/sa-ba/development-testing-support.md`
- Functional Specification: `docs/sa-ba/functional-specification-document.md`
- Use Cases: `docs/sa-ba/use-cases-user-stories.md`

For questions not covered, contact:

- Technical Lead: [Your Name/Contact]
- Business Analyst: [BA Name/Contact]

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Technical Lead | Initial MVP requirements for team training |

---

**Ready to Start Development! ✓**

Good luck with your learning project! This MVP will give your team hands-on experience building a real-world system with:

- User authentication
- Database design
- API integration
- Background jobs
- Real-time features
- Error handling

