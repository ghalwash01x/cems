# CEMS - System Architecture

## 🏛️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     CEMS Application                         │
│                    (bin/main.dart)                           │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Console UI Layer                            │    │
│  │  - Menu System                                      │    │
│  │  - Input Handling                                   │    │
│  │  - Output Formatting                                │    │
│  │  - Color-Coded Display                              │    │
│  └─────────────────┬──────────────────────────────────┘    │
│                    │                                         │
│                    ▼                                         │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Service Layer                               │    │
│  │  ┌──────────────┐  ┌──────────────┐               │    │
│  │  │   Student    │  │   Course     │               │    │
│  │  │   Service    │  │   Service    │               │    │
│  │  └──────┬───────┘  └──────┬───────┘               │    │
│  │         │                  │                        │    │
│  │         └─────────┬────────┘                        │    │
│  │                   │                                 │    │
│  │         ┌─────────▼─────────┐                      │    │
│  │         │   Enrollment      │                      │    │
│  │         │   Service         │                      │    │
│  │         └─────────┬─────────┘                      │    │
│  │                   │                                 │    │
│  │         ┌─────────▼─────────┐                      │    │
│  │         │   Report          │                      │    │
│  │         │   Service         │                      │    │
│  │         └───────────────────┘                      │    │
│  └─────────────────┬──────────────────────────────────┘    │
│                    │                                         │
│                    ▼                                         │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Model Layer                                 │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐    │    │
│  │  │ Student  │  │  Course  │  │  Enrollment  │    │    │
│  │  └──────────┘  └──────────┘  └──────────────┘    │    │
│  │                                                     │    │
│  │  ┌──────────────────────────────────────────┐    │    │
│  │  │  Grade Enum                              │    │    │
│  │  │  (A+, A, A-, B+, B, B-, C+, C, C-,      │    │    │
│  │  │   D+, D, F)                              │    │    │
│  │  └──────────────────────────────────────────┘    │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │         Utility Layer                               │    │
│  │  ┌──────────────┐  ┌──────────────────────┐       │    │
│  │  │  Validators  │  │  Console Colors      │       │    │
│  │  │  - Email     │  │  - ANSI Codes        │       │    │
│  │  │  - Phone     │  │  - Color Methods     │       │    │
│  │  │  - Course    │  │  - Formatting        │       │    │
│  │  │  - Parse     │  │                      │       │    │
│  │  └──────────────┘  └──────────────────────┘       │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 📦 Layer Responsibilities

### 1. Console UI Layer (bin/main.dart)
**Purpose**: User interaction and presentation

**Responsibilities:**
- Display menus
- Handle user input
- Format output
- Color-coded display
- Error message presentation
- Confirmation dialogs

**Key Components:**
- `CEMSApplication` class
- Menu methods
- Input handling
- Output formatting

---

### 2. Service Layer (lib/services/)
**Purpose**: Business logic and operations

#### StudentService
**Responsibilities:**
- CRUD operations for students
- Student validation
- Search functionality
- Sorting (by name, GPA)
- Duplicate prevention

**Key Methods:**
```dart
+ addStudent()
+ getStudentById()
+ updateStudent()
+ deleteStudent()
+ searchByName()
+ getTopStudents()
+ getStudentsSortedByName()
+ getStudentsSortedByGPA()
```

#### CourseService
**Responsibilities:**
- CRUD operations for courses
- Course validation
- Search functionality
- Sorting
- Duplicate prevention

**Key Methods:**
```dart
+ addCourse()
+ getCourseByCode()
+ updateCourse()
+ deleteCourse()
+ search()
+ getCoursesSortedByName()
+ getCoursesSortedByEnrollment()
```

#### EnrollmentService
**Responsibilities:**
- Manage student-course relationships
- Enrollment creation
- Grade assignment
- Drop courses
- Prevent duplicate enrollments

**Key Methods:**
```dart
+ enrollStudent()
+ assignGrade()
+ dropCourse()
+ getEnrollment()
+ getAllEnrollments()
```

#### ReportService
**Responsibilities:**
- Generate reports
- Calculate statistics
- Format output
- Analytics

**Key Methods:**
```dart
+ displayAllStudentsWithCourses()
+ displayCourseRoster()
+ displayAllCoursesWithStats()
+ displayGradeDistribution()
+ displayTopStudents()
+ displayStudentTranscript()
+ displaySystemStatistics()
```

---

### 3. Model Layer (lib/models/)
**Purpose**: Data structures and domain logic

#### Student
**Properties:**
- `id`: String
- `name`: String
- `email`: String
- `phoneNumber`: String?
- `enrollments`: List<Enrollment>

**Methods:**
```dart
+ calculateGPA(): double
+ getTotalCreditHours(): int
+ getEnrolledCoursesCount(): int
+ isEnrolledIn(courseCode): bool
+ toString(): String
+ toDetailedString(): String
```

#### Course
**Properties:**
- `courseCode`: String
- `courseName`: String
- `creditHours`: int
- `enrollments`: List<Enrollment>

**Methods:**
```dart
+ getEnrolledStudentsCount(): int
+ calculateAverageGrade(): double
+ getGradeDistribution(): Map<Grade, int>
+ hasStudent(studentId): bool
+ toString(): String
+ toDetailedString(): String
```

#### Enrollment
**Properties:**
- `student`: Student
- `course`: Course
- `grade`: Grade?
- `enrollmentDate`: DateTime

**Methods:**
```dart
+ updateGrade(grade): void
+ isGraded(): bool
+ toString(): String
+ toDetailedString(): String
```

#### Grade (Enum)
**Values:**
- A+ (4.0), A (4.0), A- (3.7)
- B+ (3.3), B (3.0), B- (2.7)
- C+ (2.3), C (2.0), C- (1.7)
- D+ (1.3), D (1.0)
- F (0.0)

**Methods:**
```dart
+ fromString(grade): Grade?
+ getColorCode(): String
+ getColoredDisplay(): String
+ toString(): String
```

---

### 4. Utility Layer (lib/utils/)
**Purpose**: Helper functions and cross-cutting concerns

#### Validators
**Methods:**
```dart
+ isValidEmail(email): bool
+ isValidPhoneNumber(phone): bool
+ isNotEmpty(value): bool
+ isValidCourseCode(code): bool
+ isValidCreditHours(credits): bool
+ isValidStudentId(id): bool
+ parseInt(value): int?
+ parseDouble(value): double?
```

#### ConsoleColors
**Constants:**
- Color codes (red, green, yellow, cyan, etc.)
- Text styles (bold, underline)

**Methods:**
```dart
+ printColored(text, color): void
+ printSuccess(text): void
+ printError(text): void
+ printWarning(text): void
+ printInfo(text): void
+ printHeader(text): void
+ printDivider(): void
```

---

## 🔄 Data Flow

### Adding a Student
```
User Input (Main)
    ↓
Input Validation (UI Layer)
    ↓
StudentService.addStudent()
    ↓
Validation (Validators)
    ↓
Check Duplicates (Service)
    ↓
Create Student Object (Model)
    ↓
Store in Map (Service)
    ↓
Return Success (UI)
    ↓
Display Result (ConsoleColors)
```

### Enrolling and Grading
```
User Input (Student ID, Course Code)
    ↓
EnrollmentService.enrollStudent()
    ↓
Validate Student Exists (StudentService)
    ↓
Validate Course Exists (CourseService)
    ↓
Check Duplicate Enrollment
    ↓
Create Enrollment Object
    ↓
Add to Student.enrollments
    ↓
Add to Course.enrollments
    ↓
[Later] Assign Grade
    ↓
Update Enrollment.grade
    ↓
Auto-recalculate Student.calculateGPA()
```

### Generating Reports
```
User Selects Report
    ↓
ReportService.displayReport()
    ↓
Fetch Data (StudentService/CourseService)
    ↓
Calculate Statistics (Models)
    ↓
Format Output (ConsoleColors)
    ↓
Display to User
```

---

## 🗄️ Data Storage

### In-Memory Storage Structure

```dart
// StudentService
Map<String, Student> _students = {
  "S001": Student(...),
  "S002": Student(...),
  // Key = Student ID, Value = Student object
};

// CourseService
Map<String, Course> _courses = {
  "CS101": Course(...),
  "MATH201": Course(...),
  // Key = Course Code, Value = Course object
};

// Enrollments stored bidirectionally:
Student.enrollments = [
  Enrollment(student: this, course: CS101, grade: A),
  Enrollment(student: this, course: MATH201, grade: B+),
];

Course.enrollments = [
  Enrollment(student: S001, course: this, grade: A),
  Enrollment(student: S002, course: this, grade: B),
];
```

### Advantages
- **O(1) lookup** by ID/code
- **Memory efficient** (bidirectional refs, no duplication)
- **Easy cascade deletions** (iterate and clean)
- **Fast searches** (hash map based)

---

## 🔐 Validation Strategy

### Multi-Layer Validation

```
┌─────────────────────────────────────┐
│  Layer 1: Format Validation         │
│  (Validators utility class)         │
│  - Email regex                      │
│  - Phone format                     │
│  - Course code format               │
│  - Credit hours range               │
└─────────────┬───────────────────────┘
              ↓
┌─────────────────────────────────────┐
│  Layer 2: Business Logic Validation │
│  (Service classes)                  │
│  - Duplicate checks                 │
│  - Existence checks                 │
│  - Relationship validation          │
└─────────────┬───────────────────────┘
              ↓
┌─────────────────────────────────────┐
│  Layer 3: State Validation          │
│  (Model classes)                    │
│  - Data consistency                 │
│  - Relationship integrity           │
└─────────────────────────────────────┘
```

---

## 🎨 Design Patterns Used

### 1. Service Layer Pattern
**Purpose**: Separate business logic from presentation

**Implementation:**
- Service classes encapsulate operations
- Models focus on data
- UI focuses on presentation

### 2. Repository Pattern
**Purpose**: Abstract data access

**Implementation:**
- Services act as repositories
- In-memory storage behind services
- Can be swapped for database later

### 3. Facade Pattern
**Purpose**: Simplify complex subsystems

**Implementation:**
- ReportService acts as facade
- Coordinates multiple services
- Provides simple interface

### 4. Strategy Pattern
**Purpose**: Define family of algorithms

**Implementation:**
- Validators provide different validation strategies
- Sorting provides different sort strategies

---

## 📊 Performance Characteristics

### Time Complexity
| Operation | Complexity | Reason |
|-----------|------------|--------|
| Add Student | O(1) | Map insertion |
| Find Student by ID | O(1) | Map lookup |
| Add Course | O(1) | Map insertion |
| Find Course by Code | O(1) | Map lookup |
| Enroll Student | O(1) | Direct access + list append |
| Search Students | O(n) | Linear scan |
| Sort Students | O(n log n) | Quicksort |
| Calculate GPA | O(m) | m = enrollments |
| Generate Report | O(n) | n = entities |

### Space Complexity
| Component | Complexity |
|-----------|------------|
| Student Storage | O(n) |
| Course Storage | O(m) |
| Enrollments | O(k) |
| Total | O(n + m + k) |

---

## 🔄 Relationship Management

### Bidirectional Relationships

```dart
// When enrolling:
1. Create Enrollment object
   enrollment = Enrollment(student, course)

2. Add to Student
   student.enrollments.add(enrollment)

3. Add to Course
   course.enrollments.add(enrollment)

// When deleting Student:
1. Get all student's enrollments
2. For each enrollment:
   - Remove from course.enrollments
3. Clear student.enrollments
4. Remove student from storage

// When deleting Course:
1. Get all course's enrollments
2. For each enrollment:
   - Remove from student.enrollments
3. Clear course.enrollments
4. Remove course from storage
```

### Cascade Operations
- **Delete Student** → Remove all enrollments → Update courses
- **Delete Course** → Remove all enrollments → Update students
- **Drop Course** → Remove enrollment → Update both student and course

---

## 🎯 Design Principles

### SOLID Principles

#### Single Responsibility
- Each class has one reason to change
- Student manages student data
- StudentService manages student operations

#### Open/Closed
- Classes open for extension
- Closed for modification
- Can add new services without changing existing

#### Liskov Substitution
- Grade enum values interchangeable
- All implement same interface

#### Interface Segregation
- Services provide focused interfaces
- Clients don't depend on unused methods

#### Dependency Inversion
- EnrollmentService depends on abstractions
- Depends on StudentService/CourseService interfaces

---

## 🧩 Extension Points

### Easy to Add

1. **New Report Types**
   - Add method to ReportService
   - Use existing data access

2. **New Validations**
   - Add to Validators utility
   - Call from services

3. **New Student/Course Properties**
   - Add to model
   - Update service if needed

4. **Persistence Layer**
   - Create DatabaseService
   - Implement same interfaces
   - Swap in-memory with database

5. **Authentication**
   - Add AuthService
   - Protect operations

6. **Grading Scale Changes**
   - Modify Grade enum
   - Update calculations

---

## 📈 Scalability Considerations

### Current Limitations
- In-memory storage (lost on exit)
- Single user
- No concurrent access

### Future Enhancements
```
┌─────────────────────────────────────┐
│  Persistence Layer                  │
│  - SQLite / PostgreSQL              │
│  - File-based storage               │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  Authentication & Authorization     │
│  - User roles (Admin, Teacher, etc) │
│  - Permission system                │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  Web/Mobile Frontend                │
│  - Flutter Web/Mobile               │
│  - REST API                         │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  Additional Features                │
│  - Prerequisites                    │
│  - Waitlists                        │
│  - Scheduling                       │
│  - Notifications                    │
└─────────────────────────────────────┘
```

---

## 🧪 Testability

### Why This Design is Testable

1. **Separation of Concerns**
   - Can test services without UI
   - Can test models without services

2. **Dependency Injection**
   - Services injected to other services
   - Easy to mock

3. **Pure Functions**
   - Validators are pure functions
   - Predictable, easy to test

4. **Clear Interfaces**
   - Each service has clear API
   - Easy to write unit tests

### Example Test Structure
```dart
// Unit Test Example (pseudo-code)
test('Add student with valid data', () {
  var service = StudentService();
  var student = service.addStudent(
    id: 'S001',
    name: 'Test',
    email: 'test@test.com'
  );
  expect(student.id, equals('S001'));
  expect(service.getTotalStudents(), equals(1));
});

// Integration Test Example (pseudo-code)
test('Enroll and grade student', () {
  var studentService = StudentService();
  var courseService = CourseService();
  var enrollmentService = EnrollmentService(
    studentService,
    courseService
  );
  
  studentService.addStudent(...);
  courseService.addCourse(...);
  enrollmentService.enrollStudent(...);
  enrollmentService.assignGrade(..., Grade.a);
  
  var student = studentService.getStudentById('S001');
  expect(student.calculateGPA(), equals(4.0));
});
```

---

## 🎓 Educational Architecture

This architecture teaches:

1. **Layered Architecture** - Clear separation
2. **Service Pattern** - Business logic encapsulation
3. **OOP Principles** - Proper class design
4. **Data Structures** - Maps, Lists, efficient storage
5. **Error Handling** - Multi-layer validation
6. **Code Organization** - Modular, maintainable
7. **Design Patterns** - Real-world patterns
8. **Scalability** - Foundation for growth

---

**This architecture provides a solid foundation for a real-world application! 🏗️**

