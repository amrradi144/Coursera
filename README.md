# Coursera API - Backend Documentation

A comprehensive guide for frontend developers to integrate with the Coursera API backend.

---

## 1. Project Overview

### Project Name
**Coursera Learning Management System API**

### Project Purpose
The Coursera API is a comprehensive backend service designed to manage online course platforms. It provides functionalities for user authentication, course management, category organization, and instructor profiles. The system is built to support a scalable learning platform where users can browse, enroll, and manage courses.

### Main Features
- **User Authentication & Authorization**: Secure login/registration with JWT-based tokens and role-based access control
- **Course Management**: Full CRUD operations for courses with advanced filtering and pagination
- **Category Management**: Organize courses into categories with hierarchical structure
- **Instructor Management**: Manage instructor profiles with job titles and biographical information
- **Role-Based Access Control**: Admin and User roles with different permission levels
- **Pagination & Filtering**: Efficient data retrieval with built-in pagination and search capabilities
- **Token-Based Security**: JWT authentication with automatic token validation

### Target Users
- **End Users (Students)**: Browse courses, view categories, search for instructors
- **Administrators**: Manage courses, categories, and instructors
- **Frontend Developers**: Integrate with the API for web and mobile applications

### Business Workflow

```
User Journey (Student):
1. Register → Create an account with email and password
2. Login → Authenticate and receive JWT token
3. Browse Courses → View all available courses with pagination and search
4. View Categories → Browse course categories
5. View Instructors → See instructor profiles
6. Enroll → (Future: Add course to cart/enrollment)

Admin Workflow:
1. Login with Admin credentials
2. Manage Courses → Create, Update, Delete courses
3. Manage Categories → Create, Update, Delete categories
4. Manage Instructors → Create, Update, Delete instructors
```

---

## 2. Tech Stack

### Programming Language
- **C#** (.NET 10.0)
- **Target Framework**: .NET 10.0

### Framework
- **ASP.NET Core 10.0**: RESTful API framework
- **Entity Framework Core 10.0.3**: ORM for database operations
- **MediatR**: CQRS pattern implementation
- **JWT Bearer**: Authentication and authorization

### Database
- **Microsoft SQL Server**: Relational database for persistent data storage
- **Entity Framework Core**: Object-relational mapping (ORM)
- **Connection String**: `Data Source=.;Initial Catalog=Coursera;Integrated Security=True;Encrypt=True;Trust Server Certificate=True`

### Authentication Method
- **JWT (JSON Web Token)**: Token-based authentication
- **ASP.NET Identity**: User and role management
- **SymmetricSecurityKey**: Encryption for token signing
- **Bearer Schema**: HTTP Authorization header for token transmission

### External Services/APIs
- None currently integrated. (Ready for expansion)

### Architecture Pattern Used
- **CQRS (Command Query Responsibility Segregation)**: Separation of read and write operations
- **Clean Architecture**: Layered architecture with clear separation of concerns
- **Repository Pattern**: Data access abstraction
- **Dependency Injection**: Loose coupling through IoC container

---

## 3. System Roles

### 1. **Admin Role**
**Description**: Administrator with full system control for managing platform content.

#### Permissions:
- ✅ Create, Read, Update, Delete Courses
- ✅ Create, Read, Update, Delete Categories
- ✅ Create, Read, Update, Delete Instructors
- ✅ View all users and their data
- ✅ Access admin-protected endpoints

#### Restrictions:
- ❌ Cannot modify other admin accounts
- ❌ Cannot delete user accounts directly (future feature)

#### Accessible Endpoints:
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/course
GET    /api/course/{id}
POST   /api/course               [Admin Only]
PUT    /api/course/{id}          [Admin Only]
DELETE /api/course/{id}          [Admin Only]
GET    /api/category
GET    /api/category/{id}
POST   /api/category             [Admin Only]
PUT    /api/category/{id}        [Admin Only]
DELETE /api/category/{id}        [Admin Only]
GET    /api/instructor           [Admin Only]
GET    /api/instructor/{id}      [Admin Only]
POST   /api/instructor           [Admin Only]
PUT    /api/instructor/{id}      [Admin Only]
DELETE /api/instructor/{id}      [Admin Only]
```

#### Default Admin Account:
- **Email**: admin@coursera.com
- **Password**: Admin@Admin0
- **First Name**: System
- **Last Name**: Admin

---

### 2. **User Role**
**Description**: Regular user with limited permissions for browsing course content.

#### Permissions:
- ✅ Register and Login
- ✅ View all courses
- ✅ View all categories
- ✅ Search and filter courses
- ✅ Access own profile data

#### Restrictions:
- ❌ Cannot create, update, or delete courses
- ❌ Cannot create, update, or delete categories
- ❌ Cannot create, update, or delete instructors
- ❌ Cannot access admin endpoints

#### Accessible Endpoints:
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/course
GET    /api/course/{id}
GET    /api/category
GET    /api/category/{id}
```

---

## 4. Authentication & Authorization

### Overview
The system uses JWT (JSON Web Tokens) for stateless authentication. Upon successful login or registration, users receive an access token valid for **2 hours** and can use refresh tokens for extended sessions.

### Login Flow

**Step 1: User Submits Credentials**
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePassword123"
}
```

**Step 2: Server Validates Credentials**
- Query user database by email
- Verify password hash using ASP.NET Identity
- Check if user exists and is active

**Step 3: Generate JWT Token**
- Create JWT token with user claims
- Sign token with symmetric encryption key
- Attach token to response

**Step 4: Return Authentication Response**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "email": "user@example.com"
}
```

**Step 5: Client Stores Token**
- Store token in secure storage (localStorage, sessionStorage, or secure cookie)
- Include token in subsequent requests

---

### Registration Flow

**Step 1: User Submits Registration Data**
```
POST /api/auth/register
Content-Type: application/json

{
  "firstName": "John",
  "lastNeme": "Doe",
  "email": "john@example.com",
  "password": "SecurePassword123"
}
```

**Step 2: Server Validates Input**
- Check email format validity
- Verify password meets requirements
- Ensure email is not already registered

**Step 3: Create User Account**
- Hash password using ASP.NET Identity
- Create ApplicationUser entity with provided details
- Assign "User" role by default
- Save to database

**Step 4: Generate JWT Token**
- Create and sign JWT token with user information
- Attach token to response

**Step 5: Return Success Response**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "email": "john@example.com"
}
```

---

### JWT Structure

**JWT Composition**: Header.Payload.Signature

**Header**:
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload (Claims)**:
```json
{
  "sub": "user-id-guid",
  "email": "user@example.com",
  "role": ["User", "Admin"],
  "iss": "CourseraApi",
  "aud": "CourseraClient",
  "exp": 1718382000,
  "iat": 1718378400
}
```

**Key Details**:
- **Algorithm**: HS256 (HMAC SHA-256)
- **Issuer**: CourseraApi
- **Audience**: CourseraClient
- **Expiration**: 2 hours from issuance
- **Key**: Base64 encoded symmetric key (stored in `appsettings.json`)

---

### Refresh Token Flow

**Status**: ⚠️ **Not Currently Implemented**

The API currently issues access tokens valid for 2 hours. Frontend developers should implement token refresh logic by:
1. Detecting token expiration (check `exp` claim)
2. Redirecting user to login if no refresh mechanism is available
3. Future: Implementing refresh endpoint when available on backend

---

### Protected Routes

All endpoints requiring authentication must include the JWT token in the Authorization header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Protected Endpoints**:
- `POST /api/course` - Admin only
- `PUT /api/course/{id}` - Admin only
- `DELETE /api/course/{id}` - Admin only
- `POST /api/category` - Admin only
- `PUT /api/category/{id}` - Admin only
- `DELETE /api/category/{id}` - Admin only
- `GET /api/instructor` - Admin only
- `GET /api/instructor/{id}` - Admin only
- `POST /api/instructor` - Admin only
- `PUT /api/instructor/{id}` - Admin only
- `DELETE /api/instructor/{id}` - Admin only

---

### Required Headers

**For All Requests**:
```
Content-Type: application/json
```

**For Protected Endpoints**:
```
Authorization: Bearer <JWT_TOKEN>
```

**Token Format**:
- Type: Bearer
- Location: Authorization header
- Format: `Authorization: Bearer <token>`

---

### Authentication Error Handling

**Invalid/Expired Token**:
```json
HTTP 401 Unauthorized
{
  "message": "Unauthorized access",
  "error": "Invalid or expired token"
}
```

**Missing Authorization Header**:
```json
HTTP 401 Unauthorized
{
  "message": "Missing authorization header"
}
```

**Invalid Credentials**:
```json
HTTP 401 Unauthorized
{
  "message": "Invalid email or password"
}
```

---

## 5. Database Models

### User Model (ApplicationUser)

**Description**: Represents a registered user in the system with authentication details.

**Fields**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Id | GUID | Yes | Unique user identifier (Primary Key) |
| FirstName | string | Yes | User's first name |
| LastName | string | Yes | User's last name |
| Email | string | Yes | User's email address (unique, indexed) |
| UserName | string | Yes | Username for login (inherited from Identity) |
| PasswordHash | string | Yes | Hashed password (inherited from Identity) |
| CreatedAt | DateTime | Auto | Account creation timestamp |
| EmailConfirmed | bool | No | Email verification status |

**Relationships**:
- Has many Roles (through AspNetUserRoles table)

**Example**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "userName": "john@example.com"
}
```

---

### Course Model

**Description**: Represents an online course with comprehensive details.

**Fields**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Id | GUID | Yes | Unique course identifier (Primary Key) |
| Name | string | Yes | Course title |
| Description | string | Yes | Detailed course description |
| Price | decimal | Yes | Course price (0.00 format) |
| Rating | decimal | Yes | Average course rating (0-5) |
| ImagePath | string | Yes | URL or path to course image |
| CreatedAt | DateTime | Auto | Course creation date |
| Level | Level Enum | Yes | Difficulty level (AllLevel, Beginner, Intermediate, Export) |
| CategoryId | GUID | Yes | Foreign key to Category |
| InstructorId | GUID | Yes | Foreign key to Instructor |

**Valid Enum Values for Level**:
- `AllLevel` (1)
- `Beginner` (2)
- `Intermediate` (3)
- `Export` (4)

**Relationships**:
- Belongs to Category (one-to-many reverse)
- Belongs to Instructor (one-to-many reverse)

**Validation Rules**:
- Name: Required, non-empty string
- Description: Required, non-empty string
- Price: Must be >= 0
- Rating: Must be between 0 and 5
- ImagePath: Required, valid URL or file path
- CategoryId & InstructorId: Must reference valid existing entities

**Example**:
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440000",
  "name": "Advanced JavaScript Fundamentals",
  "description": "Master JavaScript from basics to advanced concepts",
  "price": 49.99,
  "rating": 4.8,
  "imagePath": "https://example.com/images/course-1.jpg",
  "createdAt": "2025-03-02T10:30:00Z",
  "level": "Intermediate",
  "categoryId": "770e8400-e29b-41d4-a716-446655440000",
  "instructorId": "880e8400-e29b-41d4-a716-446655440000"
}
```

---

### Category Model

**Description**: Represents a course category for organization and filtering.

**Fields**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Id | GUID | Yes | Unique category identifier (Primary Key) |
| Name | string | Yes | Category name |
| ImagePath | string | Yes | URL or path to category image |

**Relationships**:
- Has many Courses (one-to-many)

**Validation Rules**:
- Name: Required, non-empty string, unique
- ImagePath: Required, valid URL or file path

**Example**:
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440000",
  "name": "Web Development",
  "imagePath": "https://example.com/images/category-web.jpg"
}
```

---

### Instructor Model

**Description**: Represents an instructor with profile and job title information.

**Fields**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Id | GUID | Yes | Unique instructor identifier (Primary Key) |
| Name | string | Yes | Instructor's full name |
| JobTitle | JobTitle Enum | Yes | Professional designation |
| Bio | string | Yes | Professional biography |
| ImagePath | string | Yes | URL or path to instructor profile image |

**Valid Enum Values for JobTitle**:
- `FullStackDeveloper` (1)
- `BackEndDeveloper` (2)
- `FrontEndDeveloper` (3)
- `UXUIDesigner` (4)

**Relationships**:
- Has many Courses (one-to-many)

**Validation Rules**:
- Name: Required, non-empty string
- Bio: Required, non-empty string
- ImagePath: Required, valid URL or file path
- JobTitle: Must be valid enum value

**Example**:
```json
{
  "id": "880e8400-e29b-41d4-a716-446655440000",
  "name": "Sarah Johnson",
  "jobTitle": "FullStackDeveloper",
  "bio": "10+ years of experience in full-stack web development",
  "imagePath": "https://example.com/images/instructor-sarah.jpg"
}
```

---

## 6. API Endpoints Documentation

### Authentication Endpoints

---

#### **Register New User**

**Endpoint Name**: User Registration

**Method**: POST

**URL**: `/api/auth/register`

**Description**: Creates a new user account with email and password authentication.

**Authentication Required**: No

**Allowed Roles**: Public (unauthenticated)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```json
{
  "firstName": "John",
  "lastNeme": "Doe",
  "email": "john.doe@example.com",
  "password": "SecurePassword123"
}
```

**Request Body Field Details**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| firstName | string | Yes | User's first name |
| lastNeme | string | Yes | User's last name (Note: typo in API - spelled as "lastNeme") |
| email | string | Yes | Email address (must be unique) |
| password | string | Yes | Account password |

**Path Parameters**: None

**Query Parameters**: None

**Validation Rules**:
- firstName: Required, minimum 2 characters, maximum 50 characters
- lastNeme: Required, minimum 2 characters, maximum 50 characters
- email: Required, valid email format, must not already exist in database
- password: Required, minimum 8 characters, must contain uppercase, lowercase, number, and special character

**Success Response** (200 OK):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI1NTBlODQwMC1lMjliLTQxZDQtYTcxNi00NDY2NTU0NDAwMDAiLCJlbWFpbCI6ImpvaG4uZG9lQGV4YW1wbGUuY29tIiwicm9sZSI6WyJVc2VyIl0sImlzcyI6IkNvdXJzZXJhQXBpIiwiYXVkIjoiQ291cnNlcmFDbGllbnQiLCJleHAiOjE3MTgzODIwMDAsImlhdCI6MTcxODM3ODQwMH0.signature",
  "email": "john.doe@example.com"
}
```

**Success Response Fields**:
| Field | Type | Description |
|-------|------|-------------|
| token | string | JWT access token valid for 2 hours |
| email | string | User's registered email address |

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "email": ["Email is already registered"],
    "password": ["Password does not meet complexity requirements"]
  }
}
```

**Error Response** (500 Internal Server Error):
```json
{
  "message": "An error occurred while creating the account",
  "error": "Database connection failed"
}
```

**Business Rules**:
1. Email must be unique across the system
2. Password must meet complexity requirements (8+ chars, upper, lower, number, special char)
3. User is automatically assigned the "User" role upon registration
4. Account is created in active status by default
5. Duplicate registration attempts must return clear error messages

**Frontend Notes**:
- Store the returned JWT token securely (localStorage or secure cookie)
- Include token in Authorization header for authenticated requests
- Token expires after 2 hours; implement UI to prompt re-login before expiration
- Validate email format on client-side before submission
- Implement password strength indicator
- Show clear error messages for validation failures
- Consider implementing email verification workflow in future

---

#### **User Login**

**Endpoint Name**: User Login

**Method**: POST

**URL**: `/api/auth/login`

**Description**: Authenticates user credentials and returns JWT access token.

**Authentication Required**: No

**Allowed Roles**: Public (unauthenticated)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```json
{
  "email": "john.doe@example.com",
  "password": "SecurePassword123"
}
```

**Request Body Field Details**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | Registered email address |
| password | string | Yes | Account password |

**Path Parameters**: None

**Query Parameters**: None

**Validation Rules**:
- email: Required, valid email format
- password: Required, non-empty string
- Credentials must match a registered user account

**Success Response** (200 OK):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI1NTBlODQwMC1lMjliLTQxZDQtYTcxNi00NDY2NTU0NDAwMDAiLCJlbWFpbCI6ImpvaG4uZG9lQGV4YW1wbGUuY29tIiwicm9sZSI6WyJVc2VyIl0sImlzcyI6IkNvdXJzZXJhQXBpIiwiYXVkIjoiQ291cnNlcmFDbGllbnQiLCJleHAiOjE3MTgzODIwMDAsImlhdCI6MTcxODM3ODQwMH0.signature",
  "email": "john.doe@example.com"
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Invalid email or password",
  "error": "Authentication failed"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Email and password are required",
  "errors": {
    "email": ["Email field is required"],
    "password": ["Password field is required"]
  }
}
```

**Business Rules**:
1. Email and password combination must match exactly
2. Password is case-sensitive
3. Login attempts should be rate-limited (future feature)
4. Account must be active to login
5. Failed login attempts should not reveal whether email exists

**Frontend Notes**:
- Clear token storage on logout
- Implement "Remember Me" feature securely
- Show generic error messages for security (don't distinguish between invalid email vs password)
- Add password visibility toggle
- Consider implementing "Forgot Password" link (future feature)
- Display loading state during authentication request
- Redirect to dashboard/home page on successful login
- Set up token auto-refresh mechanism (when implemented on backend)

---

### Course Endpoints

---

#### **Get All Courses**

**Endpoint Name**: Retrieve Paginated Courses

**Method**: GET

**URL**: `/api/course`

**Description**: Retrieves paginated list of all courses with optional search and filtering capabilities. Public endpoint accessible without authentication.

**Authentication Required**: No

**Allowed Roles**: Everyone (public)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**: None

**Path Parameters**: None

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| pageNumber | integer | No | 1 | Page number for pagination |
| pageSize | integer | No | 10 | Number of items per page |
| search | string | No | null | Search term to filter courses by name or description |

**Validation Rules**:
- pageNumber: Must be >= 1
- pageSize: Must be between 1 and 100
- search: Optional, string of any length

**Success Response** (200 OK):
```json
{
  "items": [
    {
      "id": "660e8400-e29b-41d4-a716-446655440000",
      "name": "Advanced JavaScript Fundamentals",
      "description": "Master JavaScript from basics to advanced concepts",
      "price": 49.99,
      "rating": 4.8,
      "imagePath": "https://example.com/images/course-1.jpg",
      "createdAt": "2025-03-02T10:30:00Z",
      "level": "Intermediate",
      "categoryId": "770e8400-e29b-41d4-a716-446655440000",
      "instructorId": "880e8400-e29b-41d4-a716-446655440000"
    },
    {
      "id": "661e8400-e29b-41d4-a716-446655440001",
      "name": "React for Beginners",
      "description": "Learn React from the ground up",
      "price": 39.99,
      "rating": 4.6,
      "imagePath": "https://example.com/images/course-2.jpg",
      "createdAt": "2025-02-15T14:20:00Z",
      "level": "Beginner",
      "categoryId": "770e8400-e29b-41d4-a716-446655440000",
      "instructorId": "881e8400-e29b-41d4-a716-446655440001"
    }
  ],
  "totalCount": 25,
  "pageNumber": 1,
  "pageSize": 10
}
```

**Response Object Structure**:
| Field | Type | Description |
|-------|------|-------------|
| items | array | Array of course objects |
| totalCount | integer | Total number of courses matching query |
| pageNumber | integer | Current page number |
| pageSize | integer | Number of items per page |

**Error Response** (400 Bad Request):
```json
{
  "message": "Invalid pagination parameters",
  "errors": {
    "pageNumber": ["Page number must be greater than 0"],
    "pageSize": ["Page size must be between 1 and 100"]
  }
}
```

**Business Rules**:
1. Default pagination: page 1, 10 items per page
2. Search is case-insensitive
3. Search filters on course name and description
4. Courses are sorted by creation date (newest first)
5. Maximum page size limited to prevent performance issues
6. Private/unpublished courses are excluded from listing (future feature)

**Frontend Notes**:
- Implement infinite scroll or pagination UI
- Show loading state while fetching
- Display "No courses found" message when results are empty
- Implement search debouncing to reduce API calls
- Cache results appropriately
- Show course cards with image, name, price, rating
- Link to course detail page on card click
- Implement filtering by level and category (will require multiple requests)
- Display total count for pagination meta information

**Example Request with Query Parameters**:
```
GET /api/course?pageNumber=2&pageSize=20&search=javascript
```

---

#### **Get Course By ID**

**Endpoint Name**: Retrieve Course Details

**Method**: GET

**URL**: `/api/course/{id}`

**Description**: Retrieves detailed information about a specific course by its ID.

**Authentication Required**: No

**Allowed Roles**: Everyone (public)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**: None

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | Unique course identifier |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID format
- id: Course with this ID must exist in database

**Success Response** (200 OK):
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440000",
  "name": "Advanced JavaScript Fundamentals",
  "description": "Master JavaScript from basics to advanced concepts including closures, promises, async/await, and more.",
  "price": 49.99,
  "rating": 4.8,
  "imagePath": "https://example.com/images/course-1.jpg",
  "createdAt": "2025-03-02T10:30:00Z",
  "level": "Intermediate",
  "categoryId": "770e8400-e29b-41d4-a716-446655440000",
  "instructorId": "880e8400-e29b-41d4-a716-446655440000"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Course not found",
  "error": "No course exists with the provided ID"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Invalid course ID format",
  "error": "ID must be a valid GUID"
}
```

**Business Rules**:
1. Course must exist in database
2. Deleted courses should not be retrievable
3. Course ID is immutable
4. All course details should be returned

**Frontend Notes**:
- Use this endpoint when user clicks on a course card
- Display full course details: name, description, price, rating, instructor, category
- Show instructor profile link
- Implement "Enroll" or "Add to Cart" button (future feature)
- Display related courses from same category
- Show course reviews/ratings
- Implement breadcrumb navigation
- Handle 404 gracefully with "Course not found" message

**Example Request**:
```
GET /api/course/660e8400-e29b-41d4-a716-446655440000
```

---

#### **Create Course** ⚠️ **Admin Only**

**Endpoint Name**: Create New Course

**Method**: POST

**URL**: `/api/course`

**Description**: Creates a new course in the system. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**:
```json
{
  "name": "Advanced TypeScript Patterns",
  "description": "Deep dive into advanced TypeScript patterns and techniques",
  "price": 59.99,
  "rating": 0,
  "imagePath": "https://example.com/images/typescript-advanced.jpg",
  "createdAt": "2025-03-13T00:00:00Z",
  "level": "Export",
  "categoryId": "770e8400-e29b-41d4-a716-446655440000",
  "instructorId": "880e8400-e29b-41d4-a716-446655440000"
}
```

**Request Body Field Details**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Course title |
| description | string | Yes | Detailed course description |
| price | decimal | Yes | Course price (format: 0.00) |
| rating | decimal | No | Initial rating (usually 0, range 0-5) |
| imagePath | string | Yes | URL or path to course image |
| createdAt | DateTime | Yes | Course creation date (ISO 8601 format) |
| level | string | Yes | Difficulty level (AllLevel, Beginner, Intermediate, Export) |
| categoryId | GUID | Yes | ID of existing category |
| instructorId | GUID | Yes | ID of existing instructor |

**Path Parameters**: None

**Query Parameters**: None

**Validation Rules**:
- name: Required, non-empty, min 3 chars, max 200 chars
- description: Required, non-empty, min 10 chars, max 5000 chars
- price: Required, >= 0, max 999999.99
- rating: Optional, between 0 and 5
- imagePath: Required, valid URL format
- createdAt: Required, valid DateTime, cannot be in future
- level: Required, must match enum values
- categoryId: Required, must reference existing category
- instructorId: Required, must reference existing instructor

**Success Response** (200 OK):
```json
{
  "id": "662e8400-e29b-41d4-a716-446655440002"
}
```

**Response Object**:
| Field | Type | Description |
|-------|------|-------------|
| id | GUID | ID of newly created course |

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to create courses"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "name": ["Name is required and must be between 3 and 200 characters"],
    "description": ["Description must be at least 10 characters"],
    "categoryId": ["Category with this ID does not exist"],
    "instructorId": ["Instructor with this ID does not exist"]
  }
}
```

**Business Rules**:
1. Only users with Admin role can create courses
2. Category and Instructor must exist before course creation
3. Price cannot be negative
4. Rating defaults to 0 if not provided
5. Created courses are immediately available for browsing
6. CreatedAt should reflect actual creation time

**Frontend Notes**:
- This endpoint should only be accessible from admin dashboard
- Implement form with fields for all required properties
- Add category and instructor dropdowns (fetch from respective endpoints)
- Implement level selector dropdown
- Add image upload functionality
- Show success notification on creation
- Redirect to course detail page or course list after creation
- Implement form validation matching backend rules
- Show loading state during submission
- Handle errors gracefully with specific error messages

---

#### **Update Course** ⚠️ **Admin Only**

**Endpoint Name**: Update Existing Course

**Method**: PUT

**URL**: `/api/course/{id}`

**Description**: Updates an existing course with new information. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**:
```json
{
  "name": "Advanced TypeScript Patterns - Updated",
  "description": "Deep dive into advanced TypeScript patterns, techniques, and best practices",
  "price": 69.99,
  "rating": 4.7,
  "imagePath": "https://example.com/images/typescript-advanced-v2.jpg",
  "createdAt": "2025-03-13T00:00:00Z",
  "level": "Export",
  "categoryId": "770e8400-e29b-41d4-a716-446655440000",
  "instructorId": "880e8400-e29b-41d4-a716-446655440000"
}
```

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | ID of course to update |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID and reference existing course
- All request body fields follow same rules as Create endpoint
- Rating: Must be between 0 and 5

**Success Response** (204 No Content):
```
HTTP 204 No Content
(Empty response body)
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to update courses"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Course not found",
  "error": "No course exists with the provided ID"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "price": ["Price cannot be negative"],
    "rating": ["Rating must be between 0 and 5"],
    "categoryId": ["Category with this ID does not exist"]
  }
}
```

**Business Rules**:
1. Only Admin role can update courses
2. Course must exist in database
3. Cannot update course ID
4. All fields are updated atomically (all or nothing)
5. CreatedAt timestamp should not change on update (remains original creation date)
6. Changes take effect immediately

**Frontend Notes**:
- Link to this endpoint from edit button in course detail/admin panel
- Pre-fill form with existing course data
- Show confirmation dialog before submitting update
- Implement same validation as Create endpoint
- Show success message "Course updated successfully"
- Show loading state during submission
- Handle 404 gracefully (course may have been deleted)
- Implement optimistic UI updates or refetch after success
- Allow canceling edit without changes

---

#### **Delete Course** ⚠️ **Admin Only**

**Endpoint Name**: Delete Course

**Method**: DELETE

**URL**: `/api/course/{id}`

**Description**: Permanently removes a course from the system. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**: None

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | ID of course to delete |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID format
- id: Course must exist in database

**Success Response** (204 No Content):
```
HTTP 204 No Content
(Empty response body)
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to delete courses"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Course not found",
  "error": "No course exists with the provided ID"
}
```

**Business Rules**:
1. Only Admin role can delete courses
2. Deletion is permanent and irreversible
3. Deleted courses cannot be recovered
4. Enrolled users should be notified (future feature)
5. Course history/records may be retained in audit logs (future feature)

**Frontend Notes**:
- Always show confirmation dialog before deletion
- Include course name in confirmation message: "Are you sure you want to delete 'Course Name'?"
- Show warning about permanent deletion
- Disable delete button during submission
- Show success message after deletion
- Redirect to course list page after successful deletion
- Handle 404 gracefully
- Optionally implement soft delete (mark as archived) in future

---

### Category Endpoints

---

#### **Get All Categories**

**Endpoint Name**: Retrieve All Categories

**Method**: GET

**URL**: `/api/category`

**Description**: Retrieves all course categories. Public endpoint with no pagination required.

**Authentication Required**: No

**Allowed Roles**: Everyone (public)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**: None

**Path Parameters**: None

**Query Parameters**: None

**Validation Rules**: None

**Success Response** (200 OK):
```json
[
  {
    "id": "770e8400-e29b-41d4-a716-446655440000",
    "name": "Web Development",
    "imagePath": "https://example.com/images/category-web.jpg"
  },
  {
    "id": "771e8400-e29b-41d4-a716-446655440001",
    "name": "Mobile Development",
    "imagePath": "https://example.com/images/category-mobile.jpg"
  },
  {
    "id": "772e8400-e29b-41d4-a716-446655440002",
    "name": "Data Science",
    "imagePath": "https://example.com/images/category-data.jpg"
  }
]
```

**Response Format**: Array of category objects

**Error Response** (500 Internal Server Error):
```json
{
  "message": "An error occurred while retrieving categories",
  "error": "Database connection failed"
}
```

**Business Rules**:
1. All categories are returned regardless of associated courses
2. Categories are sorted alphabetically by name
3. Deleted categories are excluded from results
4. No pagination is applied

**Frontend Notes**:
- Cache results in state management (categories don't change frequently)
- Use for category filter dropdowns and navigation menus
- Display category cards with image and name on home page
- Link category cards to course listing filtered by category
- Show category count (number of courses) if available
- Consider lazy-loading images for performance
- Implement search within categories (client-side filtering)

---

#### **Get Category By ID**

**Endpoint Name**: Retrieve Category Details

**Method**: GET

**URL**: `/api/category/{id}`

**Description**: Retrieves details of a specific category by its ID.

**Authentication Required**: No

**Allowed Roles**: Everyone (public)

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**: None

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | Unique category identifier |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID format
- id: Category must exist in database

**Success Response** (200 OK):
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440000",
  "name": "Web Development",
  "imagePath": "https://example.com/images/category-web.jpg"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Category not found",
  "error": "No category exists with the provided ID"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Invalid category ID format",
  "error": "ID must be a valid GUID"
}
```

**Business Rules**:
1. Category must exist in database
2. Deleted categories cannot be retrieved

**Frontend Notes**:
- Use for displaying category details page
- Show all courses in this category (will need separate course list call with categoryId filter)
- Display category image prominently
- Show category description/meta information
- Implement breadcrumb: Home > Categories > [Category Name]

---

#### **Create Category** ⚠️ **Admin Only**

**Endpoint Name**: Create New Category

**Method**: POST

**URL**: `/api/category`

**Description**: Creates a new course category. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**:
```json
{
  "name": "Cloud Computing",
  "imagePath": "https://example.com/images/category-cloud.jpg"
}
```

**Request Body Field Details**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Category name |
| imagePath | string | Yes | URL or path to category image |

**Path Parameters**: None

**Query Parameters**: None

**Validation Rules**:
- name: Required, non-empty, min 2 chars, max 100 chars, must be unique
- imagePath: Required, valid URL format

**Success Response** (200 OK):
```json
{
  "id": "773e8400-e29b-41d4-a716-446655440003"
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to create categories"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "name": ["Category name is required", "A category with this name already exists"],
    "imagePath": ["Image path must be a valid URL"]
  }
}
```

**Business Rules**:
1. Only Admin role can create categories
2. Category names must be unique
3. Name is case-sensitive for uniqueness check
4. New categories are immediately available for course assignment
5. Categories with no associated courses may be archived or deleted

**Frontend Notes**:
- Link from admin dashboard category management section
- Create form with name and image URL fields
- Add image preview while typing URL
- Show duplicate name error if user tries to use existing name
- Show success notification after creation
- Redirect to category list or detail page after creation
- Validate category name uniqueness before submission

---

#### **Update Category** ⚠️ **Admin Only**

**Endpoint Name**: Update Existing Category

**Method**: PUT

**URL**: `/api/category/{id}`

**Description**: Updates an existing category. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**:
```json
{
  "name": "Cloud Computing & DevOps",
  "imagePath": "https://example.com/images/category-cloud-updated.jpg"
}
```

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | ID of category to update |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID and reference existing category
- name: Required, min 2 chars, max 100 chars, must be unique (excluding current category)
- imagePath: Required, valid URL format

**Success Response** (200 OK):
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440000",
  "name": "Cloud Computing & DevOps",
  "imagePath": "https://example.com/images/category-cloud-updated.jpg"
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to update categories"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Category not found",
  "error": "No category exists with the provided ID"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "name": ["A category with this name already exists"]
  }
}
```

**Business Rules**:
1. Only Admin role can update categories
2. Cannot change category ID
3. Name must be unique across all categories
4. All existing courses in category maintain their association

**Frontend Notes**:
- Pre-fill form with existing category data
- Show image preview
- Warn about duplicate names
- Show confirmation dialog before updating
- Display success message after update
- Implement optimistic UI update or refetch

---

#### **Delete Category** ⚠️ **Admin Only**

**Endpoint Name**: Delete Category

**Method**: DELETE

**URL**: `/api/category/{id}`

**Description**: Removes a category from the system. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**: None

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | ID of category to delete |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID format
- id: Category must exist in database

**Success Response** (200 OK):
```json
{
  "id": "770e8400-e29b-41d4-a716-446655440000"
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to delete categories"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Category not found",
  "error": "No category exists with the provided ID"
}
```

**Business Rules**:
1. Only Admin role can delete categories
2. Cannot delete category with associated courses (business logic may vary)
3. Deletion is permanent
4. Consider implementing soft delete in future

**Frontend Notes**:
- Show confirmation dialog with category name
- Warn if category has associated courses
- Prevent deletion if courses exist (or show warning)
- Show success message after deletion
- Redirect to category list

---

### Instructor Endpoints

---

#### **Get All Instructors** ⚠️ **Admin Only**

**Endpoint Name**: Retrieve All Instructors

**Method**: GET

**URL**: `/api/instructor`

**Description**: Retrieves paginated list of all instructors. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**: None

**Path Parameters**: None

**Query Parameters**:
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| pageNumber | integer | No | 1 | Page number for pagination |
| pageSize | integer | No | 10 | Number of items per page |
| search | string | No | null | Search term to filter instructors by name |

**Validation Rules**:
- pageNumber: Must be >= 1
- pageSize: Must be between 1 and 100
- search: Optional, string of any length

**Success Response** (200 OK):
```json
{
  "items": [
    {
      "id": "880e8400-e29b-41d4-a716-446655440000",
      "name": "Sarah Johnson",
      "jobTitle": "FullStackDeveloper",
      "bio": "10+ years of experience in full-stack web development",
      "imagePath": "https://example.com/images/instructor-sarah.jpg"
    },
    {
      "id": "881e8400-e29b-41d4-a716-446655440001",
      "name": "Mike Chen",
      "jobTitle": "BackEndDeveloper",
      "bio": "Expert in scalable backend systems and microservices",
      "imagePath": "https://example.com/images/instructor-mike.jpg"
    }
  ],
  "totalCount": 15,
  "pageNumber": 1,
  "pageSize": 10
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to view instructors"
}
```

**Business Rules**:
1. Only Admin role can access instructor list
2. Search is case-insensitive and filters by name
3. Results are paginated with default size of 10

**Frontend Notes**:
- Restrict access to admin dashboard only
- Implement instructor management interface
- Show instructor cards/table with details
- Link to instructor detail page for editing
- Show number of courses per instructor
- Add search and pagination controls

---

#### **Get Instructor By ID** ⚠️ **Admin Only**

**Endpoint Name**: Retrieve Instructor Details

**Method**: GET

**URL**: `/api/instructor/{id}`

**Description**: Retrieves details of a specific instructor. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**: None

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | Unique instructor identifier |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID format
- id: Instructor must exist in database

**Success Response** (200 OK):
```json
{
  "id": "880e8400-e29b-41d4-a716-446655440000",
  "name": "Sarah Johnson",
  "jobTitle": "FullStackDeveloper",
  "bio": "10+ years of experience in full-stack web development, specializing in React and Node.js",
  "imagePath": "https://example.com/images/instructor-sarah.jpg"
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Instructor not found",
  "error": "No instructor exists with the provided ID"
}
```

**Business Rules**:
1. Only Admin role can view instructor details
2. Instructor must exist in database

**Frontend Notes**:
- Use for instructor edit form pre-fill
- Display instructor profile details
- Show courses taught by this instructor
- Link to update/delete endpoints from detail page

---

#### **Create Instructor** ⚠️ **Admin Only**

**Endpoint Name**: Create New Instructor

**Method**: POST

**URL**: `/api/instructor`

**Description**: Creates a new instructor in the system. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**:
```json
{
  "name": "Emily Rodriguez",
  "jobTitle": "FrontEndDeveloper",
  "bio": "Expert in modern frontend frameworks and responsive design",
  "imagePath": "https://example.com/images/instructor-emily.jpg"
}
```

**Request Body Field Details**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Instructor's full name |
| jobTitle | string | Yes | Job title (FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner) |
| bio | string | Yes | Professional biography |
| imagePath | string | Yes | URL or path to instructor image |

**Path Parameters**: None

**Query Parameters**: None

**Validation Rules**:
- name: Required, non-empty, min 3 chars, max 150 chars
- jobTitle: Required, must match enum values (FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner)
- bio: Required, non-empty, min 10 chars, max 2000 chars
- imagePath: Required, valid URL format

**Success Response** (200 OK):
```json
{
  "id": "882e8400-e29b-41d4-a716-446655440002"
}
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to create instructors"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "name": ["Name is required and must be between 3 and 150 characters"],
    "jobTitle": ["Job title must be one of: FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner"],
    "bio": ["Bio must be at least 10 characters"]
  }
}
```

**Business Rules**:
1. Only Admin role can create instructors
2. Job title must be from predefined enum values
3. Instructors can have multiple courses assigned to them

**Frontend Notes**:
- Restrict to admin dashboard
- Create form with name, job title dropdown, bio textarea, image URL
- Validate form before submission
- Show success message and redirect to instructor list
- Display image preview while typing URL
- Implement form validation matching backend rules

---

#### **Update Instructor** ⚠️ **Admin Only**

**Endpoint Name**: Update Existing Instructor

**Method**: PUT

**URL**: `/api/instructor/{id}`

**Description**: Updates an existing instructor's information. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**:
```json
{
  "name": "Emily Rodriguez",
  "jobTitle": "FullStackDeveloper",
  "bio": "Expert in modern frontend and backend frameworks with 8+ years of experience",
  "imagePath": "https://example.com/images/instructor-emily-updated.jpg"
}
```

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | ID of instructor to update |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID and reference existing instructor
- name: Required, min 3 chars, max 150 chars
- jobTitle: Required, must match enum values
- bio: Required, min 10 chars, max 2000 chars
- imagePath: Required, valid URL format

**Success Response** (204 No Content):
```
HTTP 204 No Content
(Empty response body)
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to update instructors"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Instructor not found",
  "error": "No instructor exists with the provided ID"
}
```

**Error Response** (400 Bad Request):
```json
{
  "message": "Validation failed",
  "errors": {
    "jobTitle": ["Invalid job title"]
  }
}
```

**Business Rules**:
1. Only Admin role can update instructors
2. Instructor must exist in database
3. All associated courses remain unchanged
4. Changes take effect immediately

**Frontend Notes**:
- Pre-fill form with existing instructor data
- Use dropdown for job title selection
- Show image preview
- Display confirmation dialog before update
- Show success message after update
- Redirect to instructor list or detail page

---

#### **Delete Instructor** ⚠️ **Admin Only**

**Endpoint Name**: Delete Instructor

**Method**: DELETE

**URL**: `/api/instructor/{id}`

**Description**: Removes an instructor from the system. Restricted to Admin role only.

**Authentication Required**: Yes

**Allowed Roles**: Admin

**Request Headers**:
```
Content-Type: application/json
Authorization: Bearer <JWT_TOKEN>
```

**Request Body**: None

**Path Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | GUID | Yes | ID of instructor to delete |

**Query Parameters**: None

**Validation Rules**:
- id: Must be valid GUID format
- id: Instructor must exist in database

**Success Response** (204 No Content):
```
HTTP 204 No Content
(Empty response body)
```

**Error Response** (401 Unauthorized):
```json
{
  "message": "Unauthorized access",
  "error": "Valid JWT token required with Admin role"
}
```

**Error Response** (403 Forbidden):
```json
{
  "message": "Access denied",
  "error": "Admin role required to delete instructors"
}
```

**Error Response** (404 Not Found):
```json
{
  "message": "Instructor not found",
  "error": "No instructor exists with the provided ID"
}
```

**Business Rules**:
1. Only Admin role can delete instructors
2. Cannot delete instructor with assigned courses (may want to implement cascade delete in future)
3. Deletion is permanent

**Frontend Notes**:
- Show confirmation dialog with instructor name
- Warn if instructor has assigned courses
- Show success message after deletion
- Redirect to instructor list

---

## 7. Frontend Requirements

### **Authentication Pages/Components**

#### Register Page (`/register` or `/auth/register`)
**Purpose**: Allow new users to create accounts

**Required Information to Display**:
- First Name input field
- Last Name input field
- Email input field
- Password input field
- Password confirmation field
- "Register" button
- Link to login page

**Recommended UI Behavior**:
- Real-time validation feedback
- Password strength indicator
- Show/hide password toggle
- Submit button disabled until all fields valid
- Loading spinner during registration

**Loading State**:
- Disable all form inputs
- Show loading spinner on button
- Display "Creating account..." message

**Error Handling**:
- Display specific field errors (email already registered, weak password)
- Show toast/alert with error message
- Keep form data if recoverable error
- Allow user to retry

**Empty State**: Not applicable

**Success Behavior**:
- Store JWT token securely
- Redirect to home/dashboard page
- Show success toast: "Account created successfully!"
- Auto-login user if token received

---

#### Login Page (`/login` or `/auth/login`)
**Purpose**: Authenticate existing users

**Required Information to Display**:
- Email input field
- Password input field
- "Sign In" button
- Link to register page
- Link to "Forgot Password" (future feature)

**Recommended UI Behavior**:
- Remember me checkbox (optional, requires secure implementation)
- Show/hide password toggle
- Auto-focus email field
- Tab navigation between fields

**Loading State**:
- Disable inputs and button
- Show loading spinner
- Display "Signing in..." message

**Error Handling**:
- Generic error message: "Invalid email or password"
- Don't reveal if email exists (security)
- Show toast/alert on error
- Preserve email input for retry

**Empty State**: Not applicable (form-based)

**Success Behavior**:
- Store JWT token
- Redirect to home/dashboard
- Show welcome message
- Load user profile if available

---

### **Course Pages/Components**

#### Home Page / Course List (`/` or `/courses`)
**Purpose**: Browse and discover courses

**Data from Endpoints**:
- `GET /api/course?pageNumber=1&pageSize=10&search=`
- `GET /api/category` (for filtering/categories)

**UI Components to Create**:
- Course card component
- Pagination controls
- Search bar
- Category filter dropdown (optional)
- Level filter dropdown (optional)
- Sorting options (price, rating, new)

**Recommended UI Behavior**:
- Display courses in grid layout (3-4 columns on desktop)
- Show course image, name, price, rating, instructor
- Hover effect with preview
- Click card to navigate to course detail

**Loading State**:
- Show skeleton loaders for course cards
- Display "Loading courses..." message
- Disable pagination buttons

**Error Handling**:
- Show error message: "Failed to load courses"
- Provide retry button
- Show empty state if no results

**Empty State**:
- Display "No courses found" message
- Suggest browsing categories
- Show popular courses instead

---

#### Course Detail Page (`/course/:id`)
**Purpose**: View detailed course information

**Data from Endpoints**:
- `GET /api/course/{id}` (course details)
- `GET /api/instructor/{id}` (instructor details, if needed)
- `GET /api/category/{id}` (category details, if needed)

**UI Components to Create**:
- Course header with image
- Course title, description, price, rating
- Instructor profile card
- Category badge
- "Enroll" or "Add to Cart" button (future feature)
- Related courses carousel
- Reviews/ratings section (future feature)

**Recommended UI Behavior**:
- Show breadcrumb navigation
- Large course image
- Sticky price/enroll button
- Expand/collapse description
- Link to instructor profile

**Loading State**:
- Show skeleton loaders
- Display "Loading course..." message
- Keep header visible

**Error Handling**:
- Show "Course not found" if 404
- Provide button to return to courses list
- Log error for debugging

**Empty State**: Not applicable (single course detail)

---

#### Category Page (`/category/:id`)
**Purpose**: View courses in a category

**Data from Endpoints**:
- `GET /api/category/{id}` (category details)
- `GET /api/course?categoryId=...` (courses in category - requires filtering)

**UI Components to Create**:
- Category header with image
- Category title
- Course list/grid
- Pagination
- Filter options

**Recommended UI Behavior**:
- Show category name prominently
- Display course count
- Filter by level
- Sort options (price, rating, newest)

**Loading State**: Same as course list

**Error Handling**: Same as course list

**Empty State**:
- "No courses in this category yet"
- Show other categories suggestion

---

### **Admin Pages (Protected)**

#### Admin Dashboard (`/admin` or `/admin/dashboard`)
**Purpose**: Admin hub for managing platform

**UI Structure**:
- Sidebar navigation
- Statistics widgets
- Quick actions
- Recent activity

**Components**:
- Total courses count
- Total categories count
- Total instructors count
- Total users count

---

#### Course Management Page (`/admin/courses`)
**Purpose**: Create, read, update, delete courses

**Data from Endpoints**:
- `GET /api/course?pageNumber=...&pageSize=...`
- `POST /api/course`
- `PUT /api/course/{id}`
- `DELETE /api/course/{id}`

**UI Components to Create**:
- Course table/list with columns: Name, Price, Rating, Level, Category, Instructor, Actions
- "Create Course" button
- Edit button for each course
- Delete button for each course
- Pagination controls
- Search/filter options

**Recommended UI Behavior**:
- Inline edit or modal form
- Sort by columns
- Bulk actions (future)
- Quick view modal

**Loading State**:
- Show loading skeleton
- Disable buttons during operations

**Error Handling**:
- Show specific validation errors
- Toast notifications
- Retry options

**Empty State**:
- "No courses created yet"
- Show "Create Course" button prominently

---

#### Create/Edit Course Modal/Page (`/admin/courses/create` or `/admin/courses/:id/edit`)
**Purpose**: Create or update courses

**Form Fields**:
- Course Name (text input)
- Description (textarea)
- Price (number input)
- Rating (number input, 0-5)
- Level (dropdown: AllLevel, Beginner, Intermediate, Export)
- Category (dropdown - fetch from `/api/category`)
- Instructor (dropdown - fetch from `/api/instructor`)
- Image Path (URL input with preview)
- Created Date (datetime picker)

**Recommended UI Behavior**:
- Form validation on change
- Image preview
- Category/Instructor search dropdowns
- Save and Cancel buttons
- Auto-save draft (optional)

**Loading State**:
- Show loading spinner while fetching dropdowns
- Disable submit button during submission

**Error Handling**:
- Field-level error messages
- Toast notification for submission errors
- Show validation errors from API

---

#### Category Management Page (`/admin/categories`)
**Purpose**: Create, read, update, delete categories

**Data from Endpoints**:
- `GET /api/category`
- `POST /api/category`
- `PUT /api/category/{id}`
- `DELETE /api/category/{id}`

**UI Components**:
- Category table: Name, Image, Courses Count, Actions
- "Create Category" button
- Edit button per category
- Delete button per category

---

#### Create/Edit Category Modal/Page
**Form Fields**:
- Category Name (text input)
- Image Path (URL input with preview)

**Recommended UI Behavior**:
- Real-time form validation
- Image preview thumbnail
- Submit and Cancel buttons

---

#### Instructor Management Page (`/admin/instructors`)
**Purpose**: Create, read, update, delete instructors

**Data from Endpoints**:
- `GET /api/instructor?pageNumber=...&pageSize=...`
- `POST /api/instructor`
- `PUT /api/instructor/{id}`
- `DELETE /api/instructor/{id}`

**UI Components**:
- Instructor table: Name, Job Title, Courses Count, Actions
- "Create Instructor" button
- Edit button per instructor
- Delete button per instructor
- Pagination

---

#### Create/Edit Instructor Modal/Page
**Form Fields**:
- Instructor Name (text input)
- Job Title (dropdown: FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner)
- Bio (textarea)
- Image Path (URL input with preview)

---

## 8. Application Flow

### **Complete User Journey**

```
┌─────────────────────────────────────────────────────────────────┐
│                    STUDENT USER FLOW                             │
└─────────────────────────────────────────────────────────────────┘

1. INITIAL VISIT
   └─> Land on Home Page (/home or /)
       └─> View featured courses and categories
       └─> No authentication required
       └─> Browse freely

2. BROWSE COURSES
   └─> GET /api/course (fetch courses with pagination)
   └─> View all courses in grid
   └─> Search courses: GET /api/course?search=keyword
   └─> Filter by category: GET /api/category + course list
   └─> Click on course card

3. VIEW COURSE DETAILS
   └─> GET /api/course/{id} (fetch course details)
   └─> Display course information
   └─> Show instructor profile
   └─> Show related courses in same category

4. AUTHENTICATION REQUIRED
   ├─> First time user?
   │  └─> Click "Register" button
   │     └─> POST /api/auth/register
   │        └─> Provide: firstName, lastNeme, email, password
   │        └─> Receive: JWT token
   │        └─> Auto-login
   │        └─> Redirect to dashboard
   │
   └─> Existing user?
      └─> Click "Login" button
         └─> POST /api/auth/login
            └─> Provide: email, password
            └─> Receive: JWT token
            └─> Store token securely
            └─> Redirect to home or dashboard

5. DASHBOARD (USER)
   └─> Display user profile
   └─> Show enrolled courses (future feature)
   └─> Show recommendations (future feature)
   └─> Navigation to browse more courses

6. LOGOUT
   └─> Clear JWT token from storage
   └─> Clear user session
   └─> Redirect to home page


┌─────────────────────────────────────────────────────────────────┐
│                    ADMIN USER FLOW                                │
└─────────────────────────────────────────────────────────────────┘

1. LOGIN
   └─> POST /api/auth/login
       └─> Email: admin@coursera.com
       └─> Password: Admin@Admin0
       └─> Receive JWT token with Admin role

2. ADMIN DASHBOARD
   └─> Access /admin
   └─> View statistics
   └─> See available management options

3. MANAGE COURSES
   ├─> View all courses: GET /api/course
   ├─> Create course:
   │  └─> Fill form (name, description, price, level, category, instructor, image, date)
   │  └─> POST /api/course
   │  └─> Success: redirect to course list
   ├─> Edit course:
   │  └─> Click edit on course
   │  └─> Fetch course details: GET /api/course/{id}
   │  └─> Modify form
   │  └─> PUT /api/course/{id}
   │  └─> Success: update course list
   └─> Delete course:
      └─> Click delete on course
      └─> Show confirmation
      └─> DELETE /api/course/{id}
      └─> Success: remove from list

4. MANAGE CATEGORIES
   ├─> View all categories: GET /api/category
   ├─> Create category:
   │  └─> POST /api/category
   │  └─> Provide: name, imagePath
   ├─> Edit category:
   │  └─> GET /api/category/{id}
   │  └─> PUT /api/category/{id}
   └─> Delete category:
      └─> DELETE /api/category/{id}

5. MANAGE INSTRUCTORS
   ├─> View all instructors: GET /api/instructor (Admin only)
   ├─> Create instructor:
   │  └─> POST /api/instructor
   │  └─> Provide: name, jobTitle, bio, imagePath
   ├─> Edit instructor:
   │  └─> GET /api/instructor/{id}
   │  └─> PUT /api/instructor/{id}
   └─> Delete instructor:
      └─> DELETE /api/instructor/{id}

6. LOGOUT
   └─> Clear admin token
   └─> Redirect to login page
```

---

### **Navigation Flow**

```
┌──────────────────┐
│    Home Page     │
│   (/home or /)   │
└────────┬─────────┘
         │
    ┌────┴────────────────────────────────┐
    │                                      │
    v                                      v
┌─────────────────┐           ┌──────────────────┐
│  Browse Courses │           │  Auth/Login      │
│  (/courses)     │           │  (/login)        │
│                 │           │  (/register)     │
│ - Grid view     │           │                  │
│ - Pagination    │           │  Create account  │
│ - Search        │           │  OR              │
│ - Filters       │           │  Sign in         │
└────────┬────────┘           └────────┬─────────┘
         │                             │
         └─────────────┬───────────────┘
                       │
                       v
            ┌──────────────────────┐
            │  Course Details      │
            │  (/course/:id)       │
            │                      │
            │ - Full description   │
            │ - Instructor info    │
            │ - Reviews/ratings    │
            │ - Enroll button      │
            └──────────┬───────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        v              v              v
    ┌────────┐   ┌────────┐   ┌─────────────┐
    │ Related│   │Category│   │   Admin     │
    │Courses │   │ Page   │   │  Dashboard  │
    │        │   │        │   │  (if Admin) │
    └────────┘   └────────┘   └─────────────┘
```

---

## 9. Validation Rules

### **All Validation Rules in One Place**

#### **User Registration**
- **FirstName**
  - Required: Yes
  - Min Length: 2 characters
  - Max Length: 50 characters
  - Pattern: Alphanumeric + spaces
  - Error: "First name must be between 2 and 50 characters"

- **LastName (lastNeme in API)**
  - Required: Yes
  - Min Length: 2 characters
  - Max Length: 50 characters
  - Pattern: Alphanumeric + spaces
  - Error: "Last name must be between 2 and 50 characters"

- **Email**
  - Required: Yes
  - Format: Valid email format (example@domain.com)
  - Uniqueness: Must not already exist in database
  - Error: "Invalid email format" OR "Email is already registered"

- **Password**
  - Required: Yes
  - Min Length: 8 characters
  - Requirements:
    - At least 1 uppercase letter (A-Z)
    - At least 1 lowercase letter (a-z)
    - At least 1 number (0-9)
    - At least 1 special character (!@#$%^&*)
  - Error: "Password must contain uppercase, lowercase, number, and special character"

#### **User Login**
- **Email**
  - Required: Yes
  - Format: Valid email format
  - Must exist in database with matching password
  - Error: "Invalid email or password"

- **Password**
  - Required: Yes
  - Case-sensitive
  - Error: "Invalid email or password"

#### **Course Creation/Update**
- **Name**
  - Required: Yes
  - Min Length: 3 characters
  - Max Length: 200 characters
  - Uniqueness: Not enforced (multiple courses can have same name)
  - Error: "Course name must be between 3 and 200 characters"

- **Description**
  - Required: Yes
  - Min Length: 10 characters
  - Max Length: 5000 characters
  - Error: "Description must be between 10 and 5000 characters"

- **Price**
  - Required: Yes
  - Type: Decimal (0.00 format)
  - Range: >= 0, <= 999999.99
  - Error: "Price must be a positive number"

- **Rating**
  - Required: No (defaults to 0)
  - Range: 0 to 5
  - Precision: Up to 2 decimal places (e.g., 4.75)
  - Error: "Rating must be between 0 and 5"

- **ImagePath**
  - Required: Yes
  - Format: Valid URL or file path
  - Error: "Image path must be a valid URL"

- **CreatedAt**
  - Required: Yes
  - Format: ISO 8601 DateTime (YYYY-MM-DDTHH:MM:SSZ)
  - Cannot be: Future date
  - Error: "Created date cannot be in the future"

- **Level**
  - Required: Yes
  - Allowed Values: AllLevel, Beginner, Intermediate, Export
  - Case-Sensitive: Yes
  - Error: "Level must be one of: AllLevel, Beginner, Intermediate, Export"

- **CategoryId**
  - Required: Yes
  - Format: Valid GUID
  - Existence: Category must exist in database
  - Error: "Category with this ID does not exist"

- **InstructorId**
  - Required: Yes
  - Format: Valid GUID
  - Existence: Instructor must exist in database
  - Error: "Instructor with this ID does not exist"

#### **Category Creation/Update**
- **Name**
  - Required: Yes
  - Min Length: 2 characters
  - Max Length: 100 characters
  - Uniqueness: Yes (no duplicate category names)
  - Error: "Category name already exists" OR "Name must be between 2 and 100 characters"

- **ImagePath**
  - Required: Yes
  - Format: Valid URL
  - Error: "Image path must be a valid URL"

#### **Instructor Creation/Update**
- **Name**
  - Required: Yes
  - Min Length: 3 characters
  - Max Length: 150 characters
  - Error: "Name must be between 3 and 150 characters"

- **JobTitle**
  - Required: Yes
  - Allowed Values: FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner
  - Case-Sensitive: Yes
  - Error: "Job title must be one of: FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner"

- **Bio**
  - Required: Yes
  - Min Length: 10 characters
  - Max Length: 2000 characters
  - Error: "Bio must be between 10 and 2000 characters"

- **ImagePath**
  - Required: Yes
  - Format: Valid URL
  - Error: "Image path must be a valid URL"

---

## 10. Error Handling

### **HTTP Status Codes**

| Status Code | Reason | Example Scenario |
|-------------|--------|------------------|
| **200 OK** | Request successful with response body | Login successful, course created |
| **204 No Content** | Request successful, no response body | Course updated, course deleted |
| **400 Bad Request** | Invalid request data or validation failed | Missing required field, invalid email format |
| **401 Unauthorized** | Authentication required or failed | Missing JWT token, invalid credentials |
| **403 Forbidden** | User authenticated but lacks permission | User role insufficient for operation |
| **404 Not Found** | Resource does not exist | Course ID not found, category not found |
| **409 Conflict** | Resource already exists (uniqueness violation) | Email already registered, duplicate category name |
| **422 Unprocessable Entity** | Validation failed on specific fields | Invalid enum value, date in future |
| **500 Internal Server Error** | Server-side error | Database connection failed, unexpected exception |
| **503 Service Unavailable** | Server temporarily unavailable | Database maintenance, server restart |

---

### **Error Response Format**

**Standard Error Response**:
```json
{
  "message": "Human-readable error message",
  "error": "Detailed error information",
  "timestamp": "2025-03-13T10:30:00Z",
  "traceId": "0HN1GH8C4P3G5:00000001"
}
```

**Validation Error Response**:
```json
{
  "message": "Validation failed",
  "errors": {
    "fieldName": ["Error message for this field"],
    "anotherField": ["Error 1", "Error 2"]
  }
}
```

---

### **Common Error Scenarios**

#### **Invalid JWT Token**
```json
HTTP 401 Unauthorized
{
  "message": "Unauthorized access",
  "error": "Invalid or expired token"
}
```

**Frontend Behavior**:
- Clear stored token
- Redirect to login page
- Show message: "Session expired. Please login again."

---

#### **Insufficient Permissions**
```json
HTTP 403 Forbidden
{
  "message": "Access denied",
  "error": "Admin role required to perform this action"
}
```

**Frontend Behavior**:
- Prevent access to admin features
- Hide admin buttons/links
- Show error toast if attempting unauthorized action
- Redirect to home page

---

#### **Resource Not Found**
```json
HTTP 404 Not Found
{
  "message": "Course not found",
  "error": "No course exists with the provided ID"
}
```

**Frontend Behavior**:
- Display user-friendly message: "Course not found"
- Provide button to return to course list
- Log error for debugging

---

#### **Validation Failed**
```json
HTTP 400 Bad Request
{
  "message": "Validation failed",
  "errors": {
    "email": ["Email is already registered"],
    "password": ["Password must contain uppercase, lowercase, number, and special character"]
  }
}
```

**Frontend Behavior**:
- Display field-level error messages
- Highlight invalid fields with red borders
- Show validation errors beneath fields
- Allow user to correct and resubmit

---

#### **Duplicate Email Registration**
```json
HTTP 400 Bad Request
{
  "message": "Validation failed",
  "errors": {
    "email": ["A user with this email already exists"]
  }
}
```

**Frontend Behavior**:
- Show error message under email field
- Suggest: "Already have an account? Login instead"
- Provide link to login page

---

#### **Invalid Credentials Login**
```json
HTTP 401 Unauthorized
{
  "message": "Invalid email or password",
  "error": "Authentication failed"
}
```

**Frontend Behavior**:
- Show generic error message (don't reveal if email exists)
- Keep email field pre-filled for retry
- Clear password field
- Show toast error notification

---

#### **Server Error**
```json
HTTP 500 Internal Server Error
{
  "message": "An error occurred while processing your request",
  "error": "Database connection failed"
}
```

**Frontend Behavior**:
- Show error message: "Something went wrong. Please try again later."
- Log error details for debugging
- Provide retry button
- Contact support link

---

### **Frontend Error Handling Best Practices**

1. **Always wrap API calls in try-catch**
   ```javascript
   try {
     const response = await fetch('/api/course', options);
     if (!response.ok) {
       throw new Error(`HTTP ${response.status}`);
     }
     return response.json();
   } catch (error) {
     handleError(error);
   }
   ```

2. **Show appropriate user feedback**
   - Toast notifications for non-blocking errors
   - Modal dialogs for critical errors
   - Inline validation errors

3. **Implement request retry logic**
   - Auto-retry for 5xx errors
   - Manual retry for 4xx errors (allow user to fix and retry)

4. **Log errors for debugging**
   - Include timestamp, endpoint, request data
   - Track error frequency for monitoring

5. **Handle network errors**
   - Timeout errors
   - Connection refused
   - No internet connection

---

## 11. Environment Variables

### **Backend Environment Variables** (appsettings.json)

#### **Database Configuration**
```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=.;Initial Catalog=Coursera;Integrated Security=True;Encrypt=True;Trust Server Certificate=True"
}
```

**Details**:
- **Data Source**: Server location (. = local, server name for remote)
- **Initial Catalog**: Database name (Coursera)
- **Integrated Security**: True = Windows authentication, False = SQL authentication
- **Encrypt**: True = Encrypted connection
- **Trust Server Certificate**: True = Accept self-signed certificates

---

#### **JWT Configuration**
```json
"JWT": {
  "Key": "YausPt63A+ndQcbSxkFxFC+F+fWEEqRXUpRwQ0tc9cM=",
  "Issuer": "CourseraApi",
  "Audience": "CourseraClient",
  "DurationInHours": 2,
  "RefreshTokenDurationInDays": 7
}
```

**Details**:
- **Key**: Base64-encoded symmetric encryption key (generate with: `openssl rand -base64 32`)
- **Issuer**: Token issuer identifier
- **Audience**: Token audience identifier
- **DurationInHours**: Access token expiration time (2 hours)
- **RefreshTokenDurationInDays**: Refresh token validity (7 days) - not yet implemented

---

#### **Logging Configuration**
```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning"
  }
}
```

**Details**:
- **Default**: General log level
- **Microsoft.AspNetCore**: ASP.NET Core framework log level

---

#### **CORS Configuration** (Future)
Not currently configured. When implementing frontend-backend integration across different domains, add:
```json
"AllowedHosts": "*"
```

---

### **Frontend Environment Variables** (To be set in .env)

```env
# API Configuration
REACT_APP_API_URL=https://localhost:7001/api
REACT_APP_API_TIMEOUT=30000

# Feature Flags
REACT_APP_ENABLE_ADMIN_FEATURES=true
REACT_APP_ENABLE_REVIEWS=false

# Analytics (Future)
REACT_APP_ANALYTICS_ID=not-set
```

---

## 12. API Response Standards

### **Success Response Format**

#### **Single Resource Response**
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440000",
  "name": "Advanced JavaScript",
  "description": "Master JavaScript",
  "price": 49.99,
  "rating": 4.8,
  "imagePath": "https://example.com/image.jpg",
  "createdAt": "2025-03-02T10:30:00Z",
  "level": "Intermediate",
  "categoryId": "770e8400-e29b-41d4-a716-446655440000",
  "instructorId": "880e8400-e29b-41d4-a716-446655440000"
}
```

---

#### **Paginated List Response**
```json
{
  "items": [
    { /* course object 1 */ },
    { /* course object 2 */ }
  ],
  "totalCount": 25,
  "pageNumber": 1,
  "pageSize": 10
}
```

**Pagination Calculation**:
- Total Pages = Math.ceil(totalCount / pageSize)
- Current Page = pageNumber
- Has Next = pageNumber < totalPages
- Has Previous = pageNumber > 1

---

#### **List Response** (Non-paginated)
```json
[
  { /* category object 1 */ },
  { /* category object 2 */ }
]
```

---

#### **ID Creation Response**
```json
{
  "id": "662e8400-e29b-41d4-a716-446655440002"
}
```

---

#### **Authentication Response**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "email": "user@example.com"
}
```

---

### **Error Response Format**

#### **Validation Error**
```json
{
  "message": "Validation failed",
  "errors": {
    "email": ["Email is required", "Email must be valid"],
    "password": ["Password must be at least 8 characters"]
  }
}
```

---

#### **General Error**
```json
{
  "message": "Course not found",
  "error": "No course exists with the provided ID"
}
```

---

### **Pagination Format**

**Query Parameters**:
```
GET /api/course?pageNumber=2&pageSize=20
```

**Response Structure**:
```json
{
  "items": [ /* array of items */ ],
  "totalCount": 100,
  "pageNumber": 2,
  "pageSize": 20
}
```

**Frontend Calculation**:
```javascript
const totalPages = Math.ceil(totalCount / pageSize);
const hasNextPage = pageNumber < totalPages;
const hasPreviousPage = pageNumber > 1;
```

---

### **Sorting Format** (Not Implemented)

**Note**: Sorting is not currently implemented in the API. Consider adding in future:
```
GET /api/course?sortBy=createdAt&sortOrder=desc
GET /api/course?sortBy=price&sortOrder=asc
```

**Recommended Fields to Sort**:
- For Courses: createdAt, price, rating, name
- For Categories: name
- For Instructors: name

---

### **Filtering Format** (Partial Implementation)

**Currently Implemented**:
```
GET /api/course?search=javascript
GET /api/instructor?search=sarah
```

**Search Behavior**:
- Case-insensitive
- Partial matching (substring search)
- Filters on entity name/title fields

**Future Filtering**:
```
GET /api/course?level=Intermediate
GET /api/course?minPrice=10&maxPrice=100
GET /api/course?categoryId=...
GET /api/course?instructorId=...
```

---

## 13. Frontend Developer Quick Start

### **Required Pages/Screens Checklist**

**Public Pages** (No authentication required):
- [ ] Home/Landing Page
- [ ] Login Page
- [ ] Register Page
- [ ] Course Browse Page
- [ ] Course Detail Page
- [ ] Category Page (courses by category)
- [ ] 404 Not Found Page
- [ ] 500 Error Page

**Protected Pages** (Authentication required - User role):
- [ ] User Dashboard/Profile Page
- [ ] Enrolled Courses Page (future feature)

**Admin Pages** (Admin role only):
- [ ] Admin Dashboard
- [ ] Course Management Page
- [ ] Create/Edit Course Page/Modal
- [ ] Category Management Page
- [ ] Create/Edit Category Page/Modal
- [ ] Instructor Management Page
- [ ] Create/Edit Instructor Page/Modal

---

### **Suggested React Folder Structure**

```
src/
├── components/
│   ├── Auth/
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   └── AuthGuard.tsx
│   ├── Course/
│   │   ├── CourseCard.tsx
│   │   ├── CourseGrid.tsx
│   │   ├── CourseDetail.tsx
│   │   └── CourseFilters.tsx
│   ├── Category/
│   │   ├── CategoryCard.tsx
│   │   ├── CategoryGrid.tsx
│   │   └── CategorySelect.tsx
│   ├── Instructor/
│   │   ├── InstructorCard.tsx
│   │   ├── InstructorProfile.tsx
│   │   └── InstructorSelect.tsx
│   ├── Admin/
│   │   ├── CourseTable.tsx
│   │   ├── CategoryTable.tsx
│   │   ├── InstructorTable.tsx
│   │   └── AdminGuard.tsx
│   ├── Common/
│   │   ├── Header.tsx
│   │   ├── Navbar.tsx
│   │   ├── Sidebar.tsx
│   │   ├── Footer.tsx
│   │   ├── Pagination.tsx
│   │   ├── SearchBar.tsx
│   │   ├── LoadingSpinner.tsx
│   │   └── ErrorBoundary.tsx
│   └── Layout/
│       ├── MainLayout.tsx
│       ├── AdminLayout.tsx
│       └── AuthLayout.tsx
├── pages/
│   ├── Home.tsx
│   ├── Login.tsx
│   ├── Register.tsx
│   ├── Courses.tsx
│   ├── CourseDetail.tsx
│   ├── Categories.tsx
│   ├── CategoryDetail.tsx
│   ├── Dashboard.tsx
│   ├── Admin/
│   │   ├── Dashboard.tsx
│   │   ├── CoursesManagement.tsx
│   │   ├── CategoriesManagement.tsx
│   │   └── InstructorsManagement.tsx
│   ├── NotFound.tsx
│   └── ErrorPage.tsx
├── services/
│   ├── api.ts (API client setup)
│   ├── courseService.ts
│   ├── categoryService.ts
│   ├── instructorService.ts
│   ├── authService.ts
│   └── tokenService.ts
├── hooks/
│   ├── useAuth.ts
│   ├── useCourses.ts
│   ├── useCategories.ts
│   ├── useInstructors.ts
│   └── useFetch.ts
├── context/
│   ├── AuthContext.tsx
│   ├── UserContext.tsx
│   └── AppContext.tsx
├── store/ (or state management)
│   ├── authSlice.ts
│   ├── courseSlice.ts
│   ├── categorySlice.ts
│   └── store.ts
├── types/
│   ├── auth.ts
│   ├── course.ts
│   ├── category.ts
│   ├── instructor.ts
│   └── common.ts
├── utils/
│   ├── constants.ts
│   ├── helpers.ts
│   ├── validation.ts
│   └── formatters.ts
├── styles/
│   ├── globals.css
│   ├── variables.css
│   └── tailwind.css
├── App.tsx
├── index.tsx
└── .env
```

---

### **Suggested State Management Approach**

**Option 1: React Context + useReducer** (Recommended for small projects)
```typescript
// AuthContext.tsx
interface AuthContextType {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  register: (firstName: string, lastName: string, email: string, password: string) => Promise<void>;
  logout: () => void;
  isAuthenticated: boolean;
  isAdmin: boolean;
}

export const AuthContext = createContext<AuthContextType | undefined>(undefined);
export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
};
```

**Option 2: Redux Toolkit** (Recommended for large projects)
```typescript
// store.ts
import { configureStore } from '@reduxjs/toolkit';
import authReducer from './slices/authSlice';
import courseReducer from './slices/courseSlice';

export const store = configureStore({
  reducer: {
    auth: authReducer,
    courses: courseReducer,
  },
});
```

**Option 3: SWR** (For data fetching)
```typescript
import useSWR from 'swr';

function useCoursess() {
  const { data, error, isLoading } = useSWR('/api/course', fetcher);
  return { courses: data, error, isLoading };
}
```

---

### **Suggested Routing Structure** (React Router)

```typescript
// App.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Public Routes */}
        <Route path="/" element={<Home />} />
        <Route path="/courses" element={<Courses />} />
        <Route path="/course/:id" element={<CourseDetail />} />
        <Route path="/categories" element={<Categories />} />
        <Route path="/category/:id" element={<CategoryDetail />} />
        
        {/* Auth Routes */}
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
        
        {/* Protected Routes */}
        <Route
          path="/dashboard"
          element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          }
        />
        
        {/* Admin Routes */}
        <Route
          path="/admin/*"
          element={
            <AdminRoute>
              <AdminLayout />
            </AdminRoute>
          }
        >
          <Route path="dashboard" element={<AdminDashboard />} />
          <Route path="courses" element={<CourseManagement />} />
          <Route path="categories" element={<CategoryManagement />} />
          <Route path="instructors" element={<InstructorManagement />} />
        </Route>
        
        {/* Error Routes */}
        <Route path="/404" element={<NotFound />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

### **Reusable Components to Create**

```typescript
// Core Components
1. AuthGuard - Protect routes requiring authentication
2. AdminGuard - Protect routes requiring admin role
3. Pagination - Reusable pagination component
4. SearchBar - Search input with debouncing
5. FilterDropdown - Reusable filter dropdown
6. Modal - Reusable modal/dialog component
7. LoadingSpinner - Loading indicator
8. ErrorAlert - Error message display
9. SuccessToast - Success notification

// Domain Components
10. CourseCard - Course preview card
11. CourseForm - Create/Edit course form
12. CategorySelect - Dropdown for category selection
13. InstructorSelect - Dropdown for instructor selection
14. RatingDisplay - Star rating component
15. PriceDisplay - Price formatting component
16. LevelBadge - Course level badge
17. JobTitleBadge - Instructor job title badge
```

---

## 14. Frontend Implementation Checklist

### **Phase 1: Setup & Authentication** ✅

- [ ] Initialize React project with TypeScript
- [ ] Install dependencies (axios/fetch, react-router, state management)
- [ ] Set up API client configuration
- [ ] Create auth context/store
- [ ] Create login page
  - [ ] Email input
  - [ ] Password input (with show/hide toggle)
  - [ ] Login button
  - [ ] Form validation
  - [ ] Error handling
  - [ ] Link to register page
  - [ ] Loading state
- [ ] Create register page
  - [ ] First name input
  - [ ] Last name input
  - [ ] Email input
  - [ ] Password input (with strength indicator)
  - [ ] Confirm password input
  - [ ] Register button
  - [ ] Form validation
  - [ ] Error handling
  - [ ] Link to login page
  - [ ] Loading state
- [ ] Implement JWT token storage (localStorage/sessionStorage/cookie)
- [ ] Create AuthGuard component for protected routes
- [ ] Implement logout functionality
- [ ] Add auth persistence (auto-login on page refresh)
- [ ] Handle token expiration
- [ ] Create error boundaries

---

### **Phase 2: Public Pages** ✅

- [ ] Create home/landing page
  - [ ] Navigation bar with logo, links, login/register buttons
  - [ ] Hero section
  - [ ] Featured courses section
  - [ ] Categories section
  - [ ] Call-to-action buttons
  - [ ] Footer
- [ ] Create courses browse page
  - [ ] Course grid/list view
  - [ ] Search functionality (GET /api/course?search=)
  - [ ] Pagination controls
  - [ ] Category filter (optional)
  - [ ] Level filter (optional)
  - [ ] Sort options (optional)
  - [ ] Loading skeleton
  - [ ] Empty state handling
  - [ ] Error state handling
- [ ] Create course detail page
  - [ ] Fetch course: GET /api/course/{id}
  - [ ] Display course image
  - [ ] Display course name, description, price, rating
  - [ ] Display instructor info
  - [ ] Display category
  - [ ] Enroll button (placeholder for future feature)
  - [ ] Related courses section
  - [ ] Loading state
  - [ ] 404 handling if course not found
- [ ] Create categories page
  - [ ] Fetch all categories: GET /api/category
  - [ ] Display category grid
  - [ ] Link to category detail page
  - [ ] Show course count per category (if available)
- [ ] Create category detail page
  - [ ] Fetch category: GET /api/category/{id}
  - [ ] Display category courses (need to filter courses by categoryId)
  - [ ] Pagination for courses
  - [ ] Filter/search within category

---

### **Phase 3: Common Components** ✅

- [ ] Create Header/Navbar component
  - [ ] Logo/brand
  - [ ] Navigation links
  - [ ] Search bar (searchable)
  - [ ] Login/Register or User menu (conditional)
  - [ ] Mobile responsive hamburger menu
- [ ] Create Footer component
  - [ ] Links
  - [ ] Copyright
  - [ ] Social media links
- [ ] Create CourseCard component
  - [ ] Course image
  - [ ] Course name
  - [ ] Price
  - [ ] Rating stars
  - [ ] Instructor name
  - [ ] Click handler (navigate to detail)
- [ ] Create Pagination component
  - [ ] Previous/Next buttons
  - [ ] Page numbers
  - [ ] Jump to page input
  - [ ] Items per page selector
- [ ] Create SearchBar component
  - [ ] Input field with debouncing
  - [ ] Clear button
  - [ ] Submit handler
- [ ] Create LoadingSpinner component
  - [ ] Animated spinner
  - [ ] Loading message
- [ ] Create ErrorAlert component
  - [ ] Error message
  - [ ] Close button
  - [ ] Retry button (if applicable)
- [ ] Create SuccessToast component
  - [ ] Success message
  - [ ] Auto-dismiss
  - [ ] Close button

---

### **Phase 4: User Dashboard** ✅

- [ ] Create user dashboard page (protected route)
  - [ ] User profile info
  - [ ] Enrolled courses (placeholder - feature not implemented)
  - [ ] Recommended courses (placeholder - feature not implemented)
  - [ ] Quick links to browse more courses
  - [ ] Logout button

---

### **Phase 5: Admin Panel - Setup** ✅

- [ ] Create AdminGuard component for admin routes
- [ ] Create admin layout with sidebar navigation
  - [ ] Dashboard link
  - [ ] Courses management link
  - [ ] Categories management link
  - [ ] Instructors management link
  - [ ] Logout button
- [ ] Create admin dashboard page
  - [ ] Statistics widgets (total courses, categories, instructors, users)
  - [ ] Quick action buttons
  - [ ] Recent activity (placeholder)

---

### **Phase 6: Admin Panel - Course Management** ✅

- [ ] Create courses management page
  - [ ] Fetch all courses: GET /api/course with pagination
  - [ ] Display courses in table/grid
  - [ ] Create new course button
  - [ ] Edit button per course (link or modal)
  - [ ] Delete button per course (with confirmation)
  - [ ] Search by name
  - [ ] Pagination controls
  - [ ] Loading state
  - [ ] Error handling
- [ ] Create create/edit course form (modal or page)
  - [ ] Course name input
  - [ ] Description textarea
  - [ ] Price input (decimal)
  - [ ] Rating input (0-5)
  - [ ] Level dropdown (AllLevel, Beginner, Intermediate, Export)
  - [ ] Category dropdown (fetch from GET /api/category)
  - [ ] Instructor dropdown (fetch from GET /api/instructor)
  - [ ] Image URL input with preview
  - [ ] Created date picker
  - [ ] Form validation
  - [ ] Submit button
  - [ ] Cancel button
  - [ ] For create: POST /api/course
  - [ ] For edit: PUT /api/course/{id}
  - [ ] Success notification
  - [ ] Error notification
  - [ ] Redirect to course list on success

---

### **Phase 7: Admin Panel - Category Management** ✅

- [ ] Create categories management page
  - [ ] Fetch all categories: GET /api/category
  - [ ] Display categories in table/grid
  - [ ] Create new category button
  - [ ] Edit button per category (link or modal)
  - [ ] Delete button per category (with confirmation)
  - [ ] Loading state
  - [ ] Error handling
- [ ] Create create/edit category form
  - [ ] Category name input
  - [ ] Image URL input with preview
  - [ ] Form validation
  - [ ] Submit button
  - [ ] Cancel button
  - [ ] For create: POST /api/category
  - [ ] For edit: PUT /api/category/{id}
  - [ ] Success notification
  - [ ] Error notification

---

### **Phase 8: Admin Panel - Instructor Management** ✅

- [ ] Create instructors management page (admin only)
  - [ ] Fetch all instructors: GET /api/instructor with pagination
  - [ ] Display instructors in table/grid
  - [ ] Create new instructor button
  - [ ] Edit button per instructor (link or modal)
  - [ ] Delete button per instructor (with confirmation)
  - [ ] Search by name
  - [ ] Pagination controls
  - [ ] Loading state
  - [ ] Error handling
- [ ] Create create/edit instructor form
  - [ ] Instructor name input
  - [ ] Job title dropdown (FullStackDeveloper, BackEndDeveloper, FrontEndDeveloper, UXUIDesigner)
  - [ ] Bio textarea
  - [ ] Image URL input with preview
  - [ ] Form validation
  - [ ] Submit button
  - [ ] Cancel button
  - [ ] For create: POST /api/instructor
  - [ ] For edit: PUT /api/instructor/{id}
  - [ ] Success notification
  - [ ] Error notification

---

### **Phase 9: Styling & UX** ✅

- [ ] Apply consistent styling (Tailwind CSS or similar)
- [ ] Implement responsive design (mobile-first)
  - [ ] Desktop (1920px)
  - [ ] Tablet (768px)
  - [ ] Mobile (320px)
- [ ] Create reusable CSS classes/Tailwind utilities
- [ ] Implement dark mode (optional)
- [ ] Add animations and transitions
- [ ] Optimize images and assets
- [ ] Test font loading and performance
- [ ] Accessibility audit (WCAG 2.1 AA)
  - [ ] Keyboard navigation
  - [ ] Screen reader testing
  - [ ] Color contrast
  - [ ] ARIA labels

---

### **Phase 10: Testing & QA** ✅

- [ ] Unit tests for services and utilities
- [ ] Component tests (React Testing Library)
- [ ] Integration tests for main flows
  - [ ] Registration flow
  - [ ] Login flow
  - [ ] Course browsing flow
  - [ ] Admin CRUD operations
- [ ] E2E tests (Cypress or Playwright)
- [ ] Cross-browser testing
  - [ ] Chrome
  - [ ] Firefox
  - [ ] Safari
  - [ ] Edge
- [ ] Performance testing
  - [ ] Lighthouse score > 90
  - [ ] Load time < 3 seconds
  - [ ] Core Web Vitals optimization
- [ ] Usability testing with real users
- [ ] Security audit
  - [ ] XSS prevention
  - [ ] CSRF protection
  - [ ] Secure token storage

---

### **Phase 11: Documentation & Deployment** ✅

- [ ] Create development setup guide (README)
- [ ] Document component API
- [ ] Create deployment guide
- [ ] Set up CI/CD pipeline
- [ ] Performance monitoring setup
- [ ] Error tracking setup (Sentry, etc.)
- [ ] Analytics setup (Google Analytics, Mixpanel, etc.)

---

### **Phase 12: Future Enhancements** (Backlog)

- [ ] User enrollment/cart system
- [ ] Course reviews and ratings system
- [ ] Email verification
- [ ] Password reset functionality
- [ ] User profile editing
- [ ] Course wishlist/favorites
- [ ] Student progress tracking
- [ ] Certificate generation
- [ ] Instructor rating system
- [ ] Advanced filtering and search
- [ ] Course recommendations
- [ ] Payment integration
- [ ] Real-time notifications
- [ ] Video hosting integration

---

## Summary

This comprehensive documentation provides all the information a frontend developer needs to build a complete frontend application for the Coursera Learning Management System. The API is well-structured with clear separation between public and admin endpoints, proper authentication using JWT, and a clean REST architecture.

**Key Points for Frontend Developers**:
1. Implement authentication first (login/register)
2. Build public pages for course browsing
3. Create admin dashboard for managing content
4. Handle all error scenarios gracefully
5. Implement proper token management and refresh logic
6. Follow the suggested folder structure for scalability
7. Implement all validation rules on the client side
8. Use the provided examples for API integration

The API is production-ready and supports scaling to a full learning platform with future enhancements planned for enrollment, payments, and advanced features.
