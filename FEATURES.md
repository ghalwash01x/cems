# CEMS - Complete Features Documentation

## 📋 Project Requirements Checklist

### ✅ Core Requirements Met

#### 1. Object-Oriented Programming (OOP)
- ✅ **Inheritance**: Grade enum with methods
- ✅ **Encapsulation**: Private fields in service classes
- ✅ **Constructors**: Custom constructors in all models
- ✅ **Methods**: Instance and static methods throughout

#### 2. Collections
- ✅ **Lists**: Used for enrollments in Student and Course classes
- ✅ **Maps**: Used in services for O(1) lookup (student ID → Student, course code → Course)
- ✅ **Sets**: Implicit duplicate prevention using Maps

#### 3. Functions and Control Flow
- ✅ Modular functions across all classes
- ✅ Control flow (if/else, switch, loops) in menu system
- ✅ Clean separation of concerns

#### 4. Error Handling and Null Safety
- ✅ Try-catch blocks throughout
- ✅ Null-safe operators (`?.`, `??`)
- ✅ Optional fields (phoneNumber, grade)
- ✅ Comprehensive input validation

#### 5. Related Objects
- ✅ Students ↔ Courses via Enrollment class
- ✅ Bidirectional relationships maintained
- ✅ Cascading deletions handled

---

## 🎯 Core Features Implementation

### 1. Student Management ✅

#### Add Student
```dart
// Location: lib/services/student_service.dart
- Validates student ID (min 3 characters)
- Validates email format and uniqueness
- Validates phone number format (optional)
- Prevents duplicate IDs and emails
```

**Implemented Features:**
- ✅ Unique ID validation
- ✅ Email format validation (regex)
- ✅ Email uniqueness check
- ✅ Phone number validation (flexible format)
- ✅ Error messages for validation failures

#### Edit Student
```dart
// Location: lib/services/student_service.dart → updateStudent()
- Update name, email, or phone number
- Re-validates email uniqueness
- Preserves unchanged fields
```

#### Delete Student
```dart
// Location: lib/services/student_service.dart → deleteStudent()
- Removes student from system
- Cascades to remove all enrollments
- Updates course enrollment lists
```

#### Additional Student Features
- ✅ Search by name (partial, case-insensitive)
- ✅ Sort by name (alphabetical)
- ✅ Sort by GPA (descending)
- ✅ View detailed student information
- ✅ Auto-calculate GPA
- ✅ Track total credit hours
- ✅ Count enrolled courses

---

### 2. Course Management ✅

#### Add Course
```dart
// Location: lib/services/course_service.dart
- Validates course code format (CS101, MATH201)
- Validates credit hours (1-6)
- Prevents duplicate course codes
```

**Implemented Features:**
- ✅ Course code format validation (regex: 2-4 letters + 3-4 digits)
- ✅ Course code uniqueness check
- ✅ Credit hours validation (1-6 range)
- ✅ Automatic uppercase normalization for codes

#### Edit Course
```dart
// Location: lib/services/course_service.dart → updateCourse()
- Update course name or credit hours
- Validates credit hours range
- Preserves unchanged fields
```

#### Delete Course
```dart
// Location: lib/services/course_service.dart → deleteCourse()
- Removes course from system
- Cascades to remove all enrollments
- Updates student enrollment lists
```

#### Additional Course Features
- ✅ Search by code or name (partial, case-insensitive)
- ✅ Sort by name
- ✅ Sort by enrollment count
- ✅ View detailed course information
- ✅ Calculate average grade
- ✅ Track enrolled student count
- ✅ Grade distribution analysis

---

### 3. Enrollment Management ✅

#### Enroll Student
```dart
// Location: lib/services/enrollment_service.dart → enrollStudent()
- Validates student exists
- Validates course exists
- Prevents duplicate enrollments
- Creates bidirectional relationship
```

**Implemented Features:**
- ✅ Duplicate enrollment prevention
- ✅ Student existence validation
- ✅ Course existence validation
- ✅ Automatic enrollment date tracking
- ✅ Bidirectional relationship maintenance

#### Assign Grade
```dart
// Location: lib/services/enrollment_service.dart → assignGrade()
- Validates enrollment exists
- Uses Grade enum (A+, A, A-, B+, B, B-, C+, C, C-, D+, D, F)
- Validates grade format
- Updates GPA automatically
```

**Grade System:**
- ✅ Enum-based grade representation
- ✅ 12 grade options (A+ to F)
- ✅ GPA points associated with each grade
- ✅ Color-coded display (Green for A, Red for F)
- ✅ Grade validation

#### Update Grade
```dart
// Same as assign grade - can update existing grades
- Validates enrollment exists
- Accepts new grade value
- Recalculates GPA
```

#### Drop Course
```dart
// Location: lib/services/enrollment_service.dart → dropCourse()
- Removes enrollment from student
- Removes enrollment from course
- Updates both entities
```

---

### 4. Reports & Analytics ✅

#### View All Students with Courses
```dart
// Location: lib/services/report_service.dart → displayAllStudentsWithCourses()
- Shows all students
- Lists their enrolled courses
- Displays grades (color-coded)
- Shows GPA and total credits
```

#### View Course Roster
```dart
// Location: lib/services/report_service.dart → displayCourseRoster()
- Shows course details
- Lists all enrolled students
- Displays student grades
- Shows enrollment count
```

#### View All Courses with Statistics
```dart
// Location: lib/services/report_service.dart → displayAllCoursesWithStats()
- Lists all courses
- Shows enrollment count per course
- Displays average grade per course
- Shows credit hours
```

#### Grade Distribution
```dart
// Location: lib/services/report_service.dart → displayGradeDistribution()
- Shows grade distribution for a course
- Counts students per grade
- Calculates percentages
- Visual bar representation
- Color-coded grades
```

#### Top Performing Students
```dart
// Location: lib/services/report_service.dart → displayTopStudents()
- Ranks students by GPA
- Configurable limit (default: 10)
- Color-coded GPA display
- Shows total credits
- Only includes students with grades
```

#### Student Transcript
```dart
// Location: lib/services/report_service.dart → displayStudentTranscript()
- Detailed student information
- Complete course history
- All grades (color-coded)
- Credit hours per course
- Cumulative GPA
```

#### System Statistics
```dart
// Location: lib/services/report_service.dart → displaySystemStatistics()
- Total students
- Total courses
- Total enrollments
- Average enrollments per student
- Average students per course
```

---

### 5. Search Functionality ✅

#### Search Students
```dart
// Location: lib/services/student_service.dart → searchByName()
- Case-insensitive partial match
- Searches in student names
- Returns list of matching students
```

#### Search Courses
```dart
// Location: lib/services/course_service.dart → search()
- Case-insensitive partial match
- Searches in both course code and name
- Returns list of matching courses
```

---

## 🎁 Bonus Features Implementation

### 1. Sorting ✅
- **Students by Name**: Alphabetical sorting
- **Students by GPA**: Descending order
- **Courses by Name**: Alphabetical sorting
- **Courses by Enrollment**: Most popular first

### 2. Dynamic Grade Updates ✅
- Can assign grades after enrollment
- Can update grades anytime
- Automatic GPA recalculation
- Grade history maintained in enrollment

### 3. Color-Coded Output ✅

**Implementation**: `lib/utils/console_colors.dart`

| Color | Usage |
|-------|-------|
| 🟢 Green | A grades, success messages |
| 🔵 Cyan | B grades, info messages, headers |
| 🟡 Yellow | C grades, warning messages |
| 🟣 Magenta | D grades |
| 🔴 Red | F grades, error messages |

### 4. Grade Enum ✅

**Implementation**: `lib/models/grade.dart`

```dart
enum Grade {
  aPlus('A+', 4.0),
  a('A', 4.0),
  aMinus('A-', 3.7),
  // ... etc
}
```

**Features:**
- Type-safe grade representation
- GPA points included
- Color methods
- String conversion
- Validation method

---

## 🏗️ Architecture Details

### Design Patterns Used

#### 1. Service Layer Pattern
- Separates business logic from presentation
- StudentService, CourseService, EnrollmentService, ReportService

#### 2. Repository Pattern
- Services act as repositories for data
- In-memory storage using Maps for fast lookup

#### 3. Validator Pattern
- Centralized validation logic in `utils/validators.dart`
- Reusable validation methods

### Data Structures

#### Student Storage
```dart
Map<String, Student> _students  // O(1) lookup by ID
```

#### Course Storage
```dart
Map<String, Course> _courses    // O(1) lookup by code
```

#### Enrollment Storage
```dart
// Stored bidirectionally:
// - In Student: List<Enrollment>
// - In Course: List<Enrollment>
```

### Validation Strategy

#### Input Validation
- Email: Regex pattern matching
- Phone: Flexible format support
- Course Code: Strict format (2-4 letters + 3-4 digits)
- Credit Hours: Range validation (1-6)
- Student ID: Minimum length

#### Business Logic Validation
- Duplicate prevention (emails, IDs, course codes)
- Existence checks (before enrollment, grade assignment)
- Relationship validation (student enrolled before grading)

---

## 📊 Statistics & Calculations

### GPA Calculation
```dart
// Formula: Sum(Grade Points × Credit Hours) / Total Credit Hours
// Location: lib/models/student.dart → calculateGPA()

Example:
- CS101 (3 credits, A = 4.0): 3 × 4.0 = 12.0
- MATH201 (4 credits, B+ = 3.3): 4 × 3.3 = 13.2
- Total: (12.0 + 13.2) / (3 + 4) = 25.2 / 7 = 3.6 GPA
```

### Average Grade Calculation
```dart
// Formula: Sum(Grade Points) / Number of Graded Enrollments
// Location: lib/models/course.dart → calculateAverageGrade()
```

### Grade Distribution
```dart
// Counts occurrences of each grade in a course
// Calculates percentages
// Location: lib/models/course.dart → getGradeDistribution()
```

---

## 🔒 Error Handling

### Types of Errors Handled

#### 1. Validation Errors
- Invalid email format
- Invalid course code
- Invalid credit hours
- Empty required fields

#### 2. State Errors
- Duplicate IDs/emails/codes
- Entity not found
- Already enrolled
- Not enrolled (when assigning grade)

#### 3. Input Errors
- Invalid integer/double parsing
- Invalid grade string
- Empty inputs

### Error Handling Strategy
```dart
try {
  // Operation
} catch (e) {
  ConsoleColors.printError('Error: $e');
}
```

---

## 🎨 User Interface Features

### Menu System
- Hierarchical navigation
- Clear option numbering
- Back to previous menu (0)
- Consistent layout

### Output Formatting
- Box drawing characters (╔═╗)
- Table layouts with alignment
- Color-coded information
- Progress indicators

### Input Handling
- Descriptive prompts
- Default value display
- Optional field handling
- Confirmation dialogs

---

## 📈 Performance Considerations

### Time Complexity
- Student lookup: O(1) using Map
- Course lookup: O(1) using Map
- Search operations: O(n) linear scan
- Sorting: O(n log n) using Dart's sort

### Space Complexity
- Storage: O(n + m + k) where n = students, m = courses, k = enrollments
- Bidirectional references maintained

---

## 🧪 Testing Capabilities

The system supports testing:
- Invalid inputs
- Edge cases (empty lists, no grades)
- Duplicate prevention
- Cascade deletions
- GPA calculations
- Search functionality
- Sorting algorithms

---

## 📚 Code Quality

### Dart Best Practices
- ✅ Null safety throughout
- ✅ Type safety with enums
- ✅ Descriptive variable names
- ✅ Documentation comments
- ✅ Separation of concerns
- ✅ DRY (Don't Repeat Yourself)
- ✅ SOLID principles

### Code Organization
```
models/      - Data structures
services/    - Business logic
utils/       - Helper functions
bin/         - Application entry point
```

---

## 🎓 Educational Value

This project demonstrates:
1. ✅ OOP principles (encapsulation, inheritance, abstraction)
2. ✅ Data structures (Lists, Maps, Sets)
3. ✅ Algorithms (sorting, searching)
4. ✅ Error handling and validation
5. ✅ Null safety
6. ✅ Modular architecture
7. ✅ Console UI design
8. ✅ Enums and pattern matching
9. ✅ Bidirectional relationships
10. ✅ Service layer pattern

---

**All project requirements met and exceeded with bonus features! 🎉**

