# Course Enrollment Management System (CEMS)

A comprehensive Dart console application for managing students, courses, and their enrollments in an educational institution.

## 🎯 Features

### Student Management
- ✅ Add, edit, and delete students
- ✅ Each student has: ID, name, email, and optional phone number
- ✅ Automatic GPA calculation
- ✅ Email validation and duplicate prevention
- ✅ Search students by name
- ✅ Sort students by name or GPA

### Course Management
- ✅ Add, edit, and delete courses
- ✅ Each course has: code, name, and credit hours
- ✅ Course code validation
- ✅ Prevent duplicate course codes
- ✅ Search courses by code or name
- ✅ Track enrollment statistics

### Enrollment Management
- ✅ Enroll students in courses
- ✅ Prevent duplicate enrollments
- ✅ Assign and update grades (A+, A, A-, B+, B, B-, C+, C, C-, D+, D, F)
- ✅ Drop courses
- ✅ Grade validation

### Reports & Analytics
- ✅ View all students with enrolled courses and grades
- ✅ View course rosters (students enrolled in each course)
- ✅ Generate statistics:
  - Total students per course
  - Average grade per course
  - Grade distribution
  - Top-performing students by GPA
- ✅ Student transcript generation
- ✅ System statistics overview

### Bonus Features
- ✅ Sort students by GPA or name
- ✅ Update grades dynamically
- ✅ Color-coded grade outputs (A = green, F = red)
- ✅ Enum for grade representation
- ✅ Beautiful formatted console output
- ✅ Comprehensive error handling
- ✅ Null safety throughout

## 🏗️ Architecture

The project follows Object-Oriented Programming principles with a clean architecture:

```
cems_2/
├── bin/
│   └── main.dart                 # Application entry point
├── lib/
│   ├── models/                   # Data models
│   │   ├── student.dart
│   │   ├── course.dart
│   │   ├── enrollment.dart
│   │   └── grade.dart            # Grade enum with GPA points
│   ├── services/                 # Business logic
│   │   ├── student_service.dart
│   │   ├── course_service.dart
│   │   ├── enrollment_service.dart
│   │   └── report_service.dart
│   └── utils/                    # Utilities
│       ├── validators.dart       # Input validation
│       └── console_colors.dart   # ANSI color codes
├── pubspec.yaml
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Dart SDK 3.0.0 or higher

### Installation

1. Clone or download the project:
```bash
cd cems_2
```

2. Get dependencies:
```bash
dart pub get
```

3. Run the application:
```bash
dart run bin/main.dart
```

## 📖 Usage

The application provides an interactive menu system:

### Main Menu
1. **Student Management** - Add, view, update, delete students
2. **Course Management** - Add, view, update, delete courses
3. **Enrollment Management** - Enroll students, assign grades, drop courses
4. **Reports & Analytics** - View various reports and statistics
5. **Search** - Search for students and courses
0. **Exit** - Close the application

### Sample Data
The application comes preloaded with sample data for demonstration:
- 3 sample students
- 3 sample courses
- 5 sample enrollments with grades

## 📊 Data Models

### Student
- `id`: String (unique identifier)
- `name`: String
- `email`: String (validated, unique)
- `phoneNumber`: String? (optional)
- `enrollments`: List<Enrollment>
- **Methods**: `calculateGPA()`, `getTotalCreditHours()`, `isEnrolledIn()`

### Course
- `courseCode`: String (unique, format: CS101)
- `courseName`: String
- `creditHours`: int (1-6)
- `enrollments`: List<Enrollment>
- **Methods**: `getEnrolledStudentsCount()`, `calculateAverageGrade()`, `getGradeDistribution()`

### Enrollment
- `student`: Student
- `course`: Course
- `grade`: Grade? (optional)
- `enrollmentDate`: DateTime
- **Methods**: `updateGrade()`, `isGraded()`

### Grade (Enum)
- `A+, A, A-, B+, B, B-, C+, C, C-, D+, D, F`
- Each grade has a GPA point value
- Color-coded display support

## 🎨 Features Showcase

### Color-Coded Output
- **Green**: A grades, success messages
- **Cyan**: B grades, information messages
- **Yellow**: C grades, warning messages
- **Magenta**: D grades
- **Red**: F grades, error messages

### Input Validation
- Email format validation
- Phone number validation
- Course code format (e.g., CS101, MATH201)
- Credit hours range (1-6)
- Duplicate prevention

### Error Handling
- Try-catch blocks throughout
- Graceful error messages
- Validation before operations
- Null safety

## 🔧 Technical Implementation

### OOP Concepts
- **Encapsulation**: Private fields with public methods
- **Abstraction**: Service classes abstract business logic
- **Composition**: Students and Courses connected via Enrollments

### Collections
- **Maps**: For fast O(1) lookup of students and courses by ID/code
- **Lists**: For ordered collections of enrollments
- **Sets**: Implicit in preventing duplicates

### Null Safety
- Optional phone numbers and grades
- Null-aware operators (`?.`, `??`)
- Non-nullable types by default

## 📝 Example Operations

### Adding a Student
```dart
studentService.addStudent(
  id: 'S001',
  name: 'Alice Johnson',
  email: 'alice@university.edu',
  phoneNumber: '555-0101',
);
```

### Enrolling in a Course
```dart
enrollmentService.enrollStudent(
  studentId: 'S001',
  courseCode: 'CS101',
);
```

### Assigning a Grade
```dart
enrollmentService.assignGrade(
  studentId: 'S001',
  courseCode: 'CS101',
  grade: Grade.a,
);
```

## 🧪 Testing

The application includes comprehensive error handling and validation. You can test:
- Invalid email formats
- Duplicate student IDs or emails
- Duplicate course codes
- Invalid course code formats
- Invalid credit hours
- Duplicate enrollments
- Grade assignments to non-enrolled students

## 👨‍💻 Development

### Adding New Features
1. Define models in `lib/models/`
2. Implement business logic in `lib/services/`
3. Add menu options in `bin/main.dart`
4. Update utilities as needed

### Code Style
- Follow Dart style guide
- Use meaningful variable names
- Add comments for complex logic
- Keep methods focused and small

## 📄 License

This project is created for educational purposes.

## 🙏 Acknowledgments

Built with Dart, demonstrating:
- Object-Oriented Programming
- Collections (Lists, Sets, Maps)
- Error handling and null safety
- Console UI design
- Data validation
- Modular architecture

---

**Developed as part of a comprehensive Dart programming course project.**

