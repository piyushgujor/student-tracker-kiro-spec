# Requirements Document

## Introduction

The Student Tracker is a web-based platform designed to help college students monitor their academic progress through attendance tracking, internal marks management, and deadline notifications. The system provides proactive alerts to help students maintain academic standards and meet important deadlines.

## Glossary

- **Student_Dashboard**: The main interface displaying academic progress summaries
- **Attendance_System**: Component responsible for tracking and calculating attendance percentages
- **Marks_Tracker**: Component managing internal assessment scores and grades
- **Notification_Engine**: System component that generates and delivers alerts to users
- **Faculty_Portal**: Interface for faculty members to input and manage student data
- **Authentication_System**: Security component managing user login and access control

## Requirements

### Requirement 1: Student Authentication and Access

**User Story:** As a student, I want to securely log into the platform, so that I can access my personal academic data.

#### Acceptance Criteria

1. WHEN a student provides valid credentials, THE Authentication_System SHALL grant access to their dashboard
2. WHEN invalid credentials are provided, THE Authentication_System SHALL deny access and display an error message
3. WHEN a student session expires, THE Authentication_System SHALL redirect to login page
4. THE Authentication_System SHALL enforce secure password requirements (minimum 8 characters, mixed case, numbers)
5. WHEN a student logs out, THE Authentication_System SHALL terminate the session completely

### Requirement 2: Attendance Tracking and Display

**User Story:** As a student, I want to view my attendance percentage for each subject, so that I can monitor my attendance status.

#### Acceptance Criteria

1. WHEN a student accesses their dashboard, THE Student_Dashboard SHALL display attendance percentage for each enrolled subject
2. THE Attendance_System SHALL calculate attendance as (classes attended / total classes) * 100
3. WHEN attendance falls below 75%, THE Student_Dashboard SHALL highlight the subject in red
4. WHEN attendance is between 75-85%, THE Student_Dashboard SHALL highlight the subject in yellow
5. WHEN attendance is above 85%, THE Student_Dashboard SHALL display the subject in green
6. THE Attendance_System SHALL update attendance data in real-time when new records are added

### Requirement 3: Internal Marks Management

**User Story:** As a student, I want to track my internal assessment marks, so that I can monitor my academic performance.

#### Acceptance Criteria

1. WHEN a student views their marks section, THE Marks_Tracker SHALL display all internal assessment scores by subject
2. THE Marks_Tracker SHALL calculate and display cumulative percentage for each subject
3. WHEN marks are below 40%, THE Marks_Tracker SHALL highlight the subject as at-risk
4. THE Marks_Tracker SHALL show individual assignment/test scores with dates
5. WHEN new marks are entered, THE Marks_Tracker SHALL update calculations immediately

### Requirement 4: Deadline and Exam Notifications

**User Story:** As a student, I want to receive notifications about upcoming deadlines and exams, so that I don't miss important submissions.

#### Acceptance Criteria

1. WHEN a deadline is within 7 days, THE Notification_Engine SHALL send a reminder notification
2. WHEN a deadline is within 24 hours, THE Notification_Engine SHALL send an urgent notification
3. WHEN an exam is scheduled within 3 days, THE Notification_Engine SHALL send an exam reminder
4. THE Notification_Engine SHALL display notifications on the dashboard upon login
5. WHEN a deadline passes, THE Notification_Engine SHALL mark it as overdue and highlight in red

### Requirement 5: Risk Assessment and Alerts

**User Story:** As a student, I want to be alerted when I'm at academic risk, so that I can take corrective action.

#### Acceptance Criteria

1. WHEN attendance drops below 75% for any subject, THE Notification_Engine SHALL generate an attendance warning
2. WHEN internal marks average falls below 40%, THE Notification_Engine SHALL generate a performance alert
3. WHEN multiple risk factors are present, THE Notification_Engine SHALL generate a comprehensive risk summary
4. THE Student_Dashboard SHALL display a risk status indicator (Green/Yellow/Red)
5. WHEN risk status changes, THE Notification_Engine SHALL notify the student immediately

### Requirement 6: Faculty Data Management

**User Story:** As a faculty member, I want to input and manage student attendance and marks, so that students have accurate academic data.

#### Acceptance Criteria

1. WHEN faculty logs in, THE Faculty_Portal SHALL display their assigned subjects and enrolled students
2. WHEN faculty marks attendance, THE Attendance_System SHALL record the data with timestamp
3. WHEN faculty enters internal marks, THE Marks_Tracker SHALL validate and store the scores
4. THE Faculty_Portal SHALL allow bulk attendance marking for entire classes
5. WHEN faculty updates data, THE Notification_Engine SHALL notify affected students of changes

### Requirement 7: Data Security and Privacy

**User Story:** As a student, I want my academic data to be secure and private, so that unauthorized users cannot access my information.

#### Acceptance Criteria

1. THE Authentication_System SHALL implement role-based access control (student, faculty, admin)
2. WHEN a user attempts unauthorized access, THE Authentication_System SHALL deny access and log the attempt
3. THE Authentication_System SHALL encrypt all sensitive data in transit and at rest
4. WHEN data is accessed, THE Authentication_System SHALL log all access attempts with timestamps
5. THE Authentication_System SHALL automatically lock accounts after 5 failed login attempts

### Requirement 8: Dashboard User Interface

**User Story:** As a student, I want an intuitive dashboard interface, so that I can easily navigate and understand my academic status.

#### Acceptance Criteria

1. WHEN a student logs in, THE Student_Dashboard SHALL display a summary of all key metrics
2. THE Student_Dashboard SHALL use color coding for quick visual assessment (Green/Yellow/Red)
3. WHEN data is loading, THE Student_Dashboard SHALL display appropriate loading indicators
4. THE Student_Dashboard SHALL be responsive and work on mobile devices
5. WHEN students interact with elements, THE Student_Dashboard SHALL provide immediate visual feedback

### Requirement 9: Data Persistence and Backup

**User Story:** As a system administrator, I want reliable data storage and backup, so that academic records are never lost.

#### Acceptance Criteria

1. THE Attendance_System SHALL persist all attendance records with timestamps
2. THE Marks_Tracker SHALL maintain complete history of all grade entries and modifications
3. WHEN data is modified, THE Authentication_System SHALL create audit trails
4. THE Authentication_System SHALL perform automated daily backups of all data
5. WHEN system failures occur, THE Authentication_System SHALL recover data from the most recent backup

### Requirement 10: Notification Delivery System

**User Story:** As a student, I want to receive notifications through multiple channels, so that I don't miss important alerts.

#### Acceptance Criteria

1. THE Notification_Engine SHALL deliver notifications through in-app dashboard alerts
2. WHERE email is configured, THE Notification_Engine SHALL send email notifications
3. THE Notification_Engine SHALL maintain a notification history for each student
4. WHEN notifications are delivered, THE Notification_Engine SHALL track delivery status
5. THE Notification_Engine SHALL allow students to configure notification preferences