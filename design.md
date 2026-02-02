# Design Document: Student Tracker Platform

## Overview

The Student Tracker is a web-based platform built using a modern three-tier architecture with a React frontend, Node.js/Express backend, and PostgreSQL database. The system implements [MVC architectural pattern](https://htmx.org/essays/mvc/) for clear separation of concerns and follows [RESTful API principles](https://api7.ai/learning-center/api-101/restful-api-best-practices) for scalable client-server communication.

The platform provides real-time academic progress tracking through attendance monitoring, internal marks management, and proactive notification systems. Security is implemented through [JWT-based authentication with role-based access control](https://www.csharp.com/article/jwt-role-based-authentication-authorization-in-net/), ensuring data privacy and appropriate access levels for students and faculty.

## Architecture

### System Architecture

```mermaid
graph TB
    subgraph "Client Tier"
        UI[React Frontend]
        Mobile[Mobile Browser]
    end
    
    subgraph "Application Tier"
        API[Express.js API Server]
        Auth[Authentication Service]
        Notif[Notification Engine]
    end
    
    subgraph "Data Tier"
        DB[(PostgreSQL Database)]
        Cache[(Redis Cache)]
    end
    
    UI --> API
    Mobile --> API
    API --> Auth
    API --> Notif
    API --> DB
    API --> Cache
    Auth --> DB
    Notif --> DB
```

### Technology Stack

**Frontend:**
- React 18 with TypeScript for type safety
- Material-UI for consistent design system
- React Router for client-side routing
- Axios for HTTP client communication

**Backend:**
- Node.js with Express.js framework
- TypeScript for enhanced development experience
- JWT for stateless authentication
- bcrypt for password hashing
- node-cron for scheduled notifications

**Database:**
- PostgreSQL for relational data storage
- Redis for session caching and real-time data
- Database connection pooling for performance

**Infrastructure:**
- HTTPS/TLS for secure communication
- CORS configuration for cross-origin requests
- Rate limiting for API protection
- Logging with Winston for monitoring

## Components and Interfaces

### Frontend Components

**Authentication Components:**
- `LoginForm`: Handles user credential input and validation
- `AuthGuard`: Route protection based on user roles
- `SessionManager`: Manages JWT token lifecycle

**Dashboard Components:**
- `StudentDashboard`: Main interface displaying academic summary
- `AttendanceCard`: Visual attendance percentage display with color coding
- `MarksCard`: Internal assessment scores and trends
- `NotificationPanel`: Real-time alerts and notifications
- `RiskIndicator`: Visual risk status (Green/Yellow/Red)

**Faculty Components:**
- `FacultyPortal`: Faculty-specific interface
- `AttendanceMarker`: Bulk attendance marking interface
- `MarksEntry`: Internal marks input and validation
- `StudentList`: Enrolled students management

### Backend Services

**Authentication Service:**
```typescript
interface AuthService {
  login(credentials: LoginCredentials): Promise<AuthResponse>
  validateToken(token: string): Promise<UserPayload>
  refreshToken(refreshToken: string): Promise<AuthResponse>
  logout(token: string): Promise<void>
}
```

**Attendance Service:**
```typescript
interface AttendanceService {
  markAttendance(studentId: string, subjectId: string, status: AttendanceStatus): Promise<void>
  getAttendanceByStudent(studentId: string): Promise<AttendanceRecord[]>
  calculateAttendancePercentage(studentId: string, subjectId: string): Promise<number>
  bulkMarkAttendance(attendanceData: BulkAttendanceData): Promise<void>
}
```

**Marks Service:**
```typescript
interface MarksService {
  addMarks(studentId: string, subjectId: string, marks: MarksData): Promise<void>
  getMarksByStudent(studentId: string): Promise<MarksRecord[]>
  calculateCumulativePercentage(studentId: string, subjectId: string): Promise<number>
  updateMarks(marksId: string, updatedMarks: MarksData): Promise<void>
}
```

**Notification Service:**
```typescript
interface NotificationService {
  generateRiskAlerts(studentId: string): Promise<Notification[]>
  sendDeadlineReminders(): Promise<void>
  createNotification(notification: NotificationData): Promise<void>
  getNotificationsByUser(userId: string): Promise<Notification[]>
}
```

### API Endpoints

**Authentication Endpoints:**
- `POST /api/auth/login` - User authentication
- `POST /api/auth/refresh` - Token refresh
- `POST /api/auth/logout` - Session termination

**Student Endpoints:**
- `GET /api/students/dashboard` - Dashboard data
- `GET /api/students/attendance` - Attendance records
- `GET /api/students/marks` - Internal marks
- `GET /api/students/notifications` - User notifications

**Faculty Endpoints:**
- `POST /api/faculty/attendance` - Mark attendance
- `POST /api/faculty/marks` - Enter marks
- `GET /api/faculty/students` - Enrolled students
- `PUT /api/faculty/marks/:id` - Update marks

## Data Models

### Database Schema

Based on [normalized database design principles](https://devpost.com/software/edusphere-smart-student-management-and-academic-system), the schema follows Third Normal Form (3NF) to eliminate redundancy and ensure data integrity.

```sql
-- Users table (supports both students and faculty)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role user_role NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Students table (extends users)
CREATE TABLE students (
    id UUID PRIMARY KEY REFERENCES users(id),
    student_id VARCHAR(50) UNIQUE NOT NULL,
    enrollment_year INTEGER NOT NULL,
    department VARCHAR(100) NOT NULL,
    semester INTEGER NOT NULL
);

-- Faculty table (extends users)
CREATE TABLE faculty (
    id UUID PRIMARY KEY REFERENCES users(id),
    employee_id VARCHAR(50) UNIQUE NOT NULL,
    department VARCHAR(100) NOT NULL,
    designation VARCHAR(100) NOT NULL
);

-- Subjects table
CREATE TABLE subjects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_code VARCHAR(20) UNIQUE NOT NULL,
    subject_name VARCHAR(200) NOT NULL,
    credits INTEGER NOT NULL,
    department VARCHAR(100) NOT NULL,
    semester INTEGER NOT NULL
);

-- Student-Subject enrollment
CREATE TABLE enrollments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID REFERENCES students(id),
    subject_id UUID REFERENCES subjects(id),
    faculty_id UUID REFERENCES faculty(id),
    academic_year VARCHAR(10) NOT NULL,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(student_id, subject_id, academic_year)
);

-- Attendance tracking
CREATE TABLE attendance (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    enrollment_id UUID REFERENCES enrollments(id),
    attendance_date DATE NOT NULL,
    status attendance_status NOT NULL,
    marked_by UUID REFERENCES faculty(id),
    marked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(enrollment_id, attendance_date)
);

-- Internal marks tracking
CREATE TABLE internal_marks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    enrollment_id UUID REFERENCES enrollments(id),
    assessment_type assessment_type NOT NULL,
    assessment_name VARCHAR(200) NOT NULL,
    max_marks INTEGER NOT NULL,
    obtained_marks DECIMAL(5,2) NOT NULL,
    assessment_date DATE NOT NULL,
    entered_by UUID REFERENCES faculty(id),
    entered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Deadlines and exams
CREATE TABLE deadlines (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id UUID REFERENCES subjects(id),
    title VARCHAR(200) NOT NULL,
    description TEXT,
    deadline_date TIMESTAMP NOT NULL,
    deadline_type deadline_type NOT NULL,
    created_by UUID REFERENCES faculty(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notifications
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    notification_type notification_type NOT NULL,
    priority priority_level NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Enum types
CREATE TYPE user_role AS ENUM ('student', 'faculty', 'admin');
CREATE TYPE attendance_status AS ENUM ('present', 'absent', 'late');
CREATE TYPE assessment_type AS ENUM ('quiz', 'assignment', 'midterm', 'project');
CREATE TYPE deadline_type AS ENUM ('assignment', 'exam', 'project', 'submission');
CREATE TYPE notification_type AS ENUM ('attendance_warning', 'marks_alert', 'deadline_reminder', 'exam_reminder');
CREATE TYPE priority_level AS ENUM ('low', 'medium', 'high', 'urgent');
```

### Data Relationships

**Key Relationships:**
- Users → Students/Faculty (1:1 inheritance relationship)
- Students → Enrollments (1:N - student can enroll in multiple subjects)
- Subjects → Enrollments (1:N - subject can have multiple students)
- Enrollments → Attendance (1:N - multiple attendance records per enrollment)
- Enrollments → Internal_Marks (1:N - multiple assessments per enrollment)
- Faculty → Enrollments (1:N - faculty teaches multiple subjects)

### Business Logic Models

**Attendance Calculation:**
```typescript
interface AttendanceCalculation {
  totalClasses: number;
  attendedClasses: number;
  percentage: number;
  status: 'safe' | 'warning' | 'critical'; // >85%, 75-85%, <75%
}
```

**Risk Assessment:**
```typescript
interface RiskAssessment {
  attendanceRisk: boolean; // <75% in any subject
  marksRisk: boolean; // <40% average in any subject
  overallRisk: 'low' | 'medium' | 'high';
  riskFactors: string[];
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Authentication Access Control
*For any* user credentials and role combination, the authentication system should grant access if and only if the credentials are valid and the requested resource matches the user's role permissions.
**Validates: Requirements 1.1, 1.2, 7.1, 7.2**

### Property 2: Password Validation Consistency
*For any* password input, the authentication system should reject passwords that don't meet security requirements (minimum 8 characters, mixed case, numbers) and accept those that do.
**Validates: Requirements 1.4**

### Property 3: Session Management Integrity
*For any* user session, after logout or expiration, no authenticated operations should be possible using that session token.
**Validates: Requirements 1.3, 1.5**

### Property 4: Attendance Calculation Accuracy
*For any* student enrollment with attendance records, the calculated attendance percentage should equal (attended classes / total classes) × 100.
**Validates: Requirements 2.2**

### Property 5: Visual Status Indicators Consistency
*For any* academic metric (attendance percentage, marks average), the color coding should consistently reflect the risk level: red for critical (<75% attendance, <40% marks), yellow for warning (75-85% attendance), and green for safe (>85% attendance, >40% marks).
**Validates: Requirements 2.3, 2.4, 2.5, 3.3, 8.2**

### Property 6: Real-time Data Updates
*For any* data modification (attendance marking, marks entry, risk status change), all dependent calculations and displays should update immediately without requiring page refresh.
**Validates: Requirements 2.6, 3.5, 5.5**

### Property 7: Comprehensive Data Display
*For any* student dashboard access, all enrolled subjects with their attendance percentages, marks, and risk indicators should be displayed.
**Validates: Requirements 2.1, 3.1, 8.1**

### Property 8: Deadline Notification Timing
*For any* deadline or exam, notifications should be sent at appropriate intervals: 7 days before for regular reminders, 24 hours before for urgent reminders, and 3 days before for exam reminders.
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 9: Risk Assessment Accuracy
*For any* student's academic data, risk alerts should be generated when attendance falls below 75% in any subject or when marks average falls below 40% in any subject.
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 10: Faculty Data Management
*For any* faculty member, they should only be able to view and modify data for students enrolled in their assigned subjects.
**Validates: Requirements 6.1, 6.2, 6.3**

### Property 11: Bulk Operations Consistency
*For any* bulk attendance marking operation, individual attendance records should be created with proper timestamps and validation as if marked individually.
**Validates: Requirements 6.4**

### Property 12: Account Security Enforcement
*For any* user account, after 5 consecutive failed login attempts, the account should be automatically locked and require administrative intervention to unlock.
**Validates: Requirements 7.5**

### Property 13: Audit Trail Completeness
*For any* data modification operation (attendance, marks, user data), a complete audit trail should be created with timestamp, user identity, and change details.
**Validates: Requirements 9.1, 9.2, 9.3**

### Property 14: Notification Delivery Reliability
*For any* generated notification, it should be delivered through all configured channels (in-app, email where configured) and delivery status should be tracked.
**Validates: Requirements 10.1, 10.2, 10.4**

### Property 15: Notification History Persistence
*For any* user, all notifications should be maintained in chronological history with read/unread status tracking.
**Validates: Requirements 10.3**

### Property 16: User Interface Responsiveness
*For any* user interaction with dashboard elements, immediate visual feedback should be provided to acknowledge the interaction.
**Validates: Requirements 8.3, 8.5**

## Error Handling

### Authentication Errors
- **Invalid Credentials**: Return standardized error response with appropriate HTTP status codes
- **Session Expiration**: Graceful redirect to login with session restoration after re-authentication
- **Account Lockout**: Clear messaging about lockout status and recovery procedures
- **Token Tampering**: Immediate session invalidation and security logging

### Data Validation Errors
- **Invalid Attendance Data**: Reject with specific validation error messages
- **Marks Out of Range**: Validate against maximum marks and provide clear feedback
- **Date Validation**: Ensure attendance dates are not in future and marks dates are reasonable
- **Duplicate Entries**: Prevent duplicate attendance for same date/student/subject

### System Errors
- **Database Connection Failures**: Graceful degradation with cached data where possible
- **External Service Failures**: Fallback mechanisms for email notifications
- **Rate Limiting**: Clear messaging when API limits are exceeded
- **Concurrent Modifications**: Optimistic locking to prevent data conflicts

### User Experience Errors
- **Network Connectivity**: Offline indicators and retry mechanisms
- **Loading States**: Appropriate loading indicators for all async operations
- **Form Validation**: Real-time validation with clear error messaging
- **Permission Errors**: User-friendly messages for unauthorized access attempts

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs
- Together they provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness

### Property-Based Testing Configuration

**Framework Selection**: 
- Frontend: `fast-check` for TypeScript/JavaScript property-based testing
- Backend: `fast-check` for Node.js/TypeScript property-based testing
- Database: Custom generators for realistic test data

**Test Configuration**:
- Minimum 100 iterations per property test due to randomization
- Each property test references its corresponding design document property
- Tag format: **Feature: student-tracker, Property {number}: {property_text}**

**Property Test Implementation Requirements**:
- Each correctness property must be implemented by a single property-based test
- Property tests should generate realistic academic data (attendance records, marks, user roles)
- Tests must validate both positive and negative cases
- All property tests must be tagged with their corresponding design property number

### Unit Testing Focus Areas

**Specific Examples**:
- Login with known valid/invalid credential pairs
- Attendance calculation with specific attendance records
- Risk assessment with known academic data scenarios

**Edge Cases**:
- Empty attendance records (new students)
- Maximum/minimum marks values
- Boundary conditions for risk thresholds (exactly 75% attendance, 40% marks)
- Leap year date handling in attendance tracking

**Integration Points**:
- Authentication middleware integration
- Database transaction handling
- External notification service integration
- Frontend-backend API contract validation

**Error Conditions**:
- Network failures during data submission
- Malformed API requests
- Concurrent user modifications
- Database constraint violations

### Test Data Management

**Realistic Data Generation**:
- Student enrollment patterns reflecting real academic calendars
- Attendance patterns with realistic absence rates
- Marks distributions following normal academic performance curves
- Faculty-subject assignments matching real university structures

**Test Environment**:
- Isolated test database with realistic schema
- Mock external services (email, SMS notifications)
- Configurable test data sets for different scenarios
- Automated test data cleanup and regeneration