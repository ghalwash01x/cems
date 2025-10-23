# Quick Start Guide - CEMS

## Running the Application

```bash
dart run bin/main.dart
```

## Sample Data

The application comes preloaded with sample data:

### Students
- **S001** - Alice Johnson (alice.johnson@university.edu)
- **S002** - Bob Smith (bob.smith@university.edu)
- **S003** - Charlie Davis (charlie.davis@university.edu)

### Courses
- **CS101** - Introduction to Computer Science (3 credits)
- **MATH201** - Calculus II (4 credits)
- **ENG102** - English Composition (3 credits)

### Sample Enrollments with Grades
- Alice: CS101 (A), MATH201 (A-)
- Bob: CS101 (B+), ENG102 (A)
- Charlie: MATH201 (B)

## Menu Navigation

### Main Menu Options
1. **Student Management** - Manage student records
2. **Course Management** - Manage course catalog
3. **Enrollment Management** - Handle student enrollments and grades
4. **Reports & Analytics** - View various reports and statistics
5. **Search** - Search for students or courses
0. **Exit** - Close the application

## Common Tasks

### Adding a New Student
1. Select `1` (Student Management)
2. Select `1` (Add Student)
3. Enter student details:
   - ID (e.g., S004)
   - Name
   - Email
   - Phone (optional - press Enter to skip)

### Adding a New Course
1. Select `2` (Course Management)
2. Select `1` (Add Course)
3. Enter course details:
   - Course Code (format: CS101, MATH201)
   - Course Name
   - Credit Hours (1-6)

### Enrolling a Student
1. Select `3` (Enrollment Management)
2. Select `1` (Enroll Student in Course)
3. Enter:
   - Student ID
   - Course Code

### Assigning a Grade
1. Select `3` (Enrollment Management)
2. Select `2` (Assign Grade)
3. Enter:
   - Student ID
   - Course Code
   - Grade (A+, A, A-, B+, B, B-, C+, C, C-, D+, D, F)

### Viewing Reports

#### View All Students with Courses
1. Select `4` (Reports & Analytics)
2. Select `1` (View All Students with Courses)

#### View Top Performing Students
1. Select `4` (Reports & Analytics)
2. Select `5` (View Top Performing Students)
3. Enter number of students to display (default: 10)

#### View Student Transcript
1. Select `4` (Reports & Analytics)
2. Select `6` (View Student Transcript)
3. Enter Student ID

#### View Course Roster
1. Select `4` (Reports & Analytics)
2. Select `2` (View Course Roster)
3. Enter Course Code

#### View Grade Distribution
1. Select `4` (Reports & Analytics)
2. Select `4` (View Grade Distribution)
3. Enter Course Code

## Grade System

### Grades and GPA Points
- **A+, A**: 4.0 (Green)
- **A-**: 3.7 (Green)
- **B+**: 3.3 (Cyan)
- **B**: 3.0 (Cyan)
- **B-**: 2.7 (Cyan)
- **C+**: 2.3 (Yellow)
- **C**: 2.0 (Yellow)
- **C-**: 1.7 (Yellow)
- **D+**: 1.3 (Magenta)
- **D**: 1.0 (Magenta)
- **F**: 0.0 (Red)

## Validation Rules

### Student
- **ID**: Minimum 3 characters
- **Email**: Valid email format, must be unique
- **Phone**: Optional, flexible format accepted

### Course
- **Course Code**: Format must be 2-4 letters + 3-4 digits (e.g., CS101)
- **Credit Hours**: Must be between 1 and 6

### Enrollment
- No duplicate enrollments allowed
- Student must exist
- Course must exist

## Tips

1. **Color Output**: The application uses ANSI color codes for better visualization
2. **Error Handling**: All inputs are validated, and helpful error messages are displayed
3. **GPA Calculation**: Automatically calculated based on grades and credit hours
4. **Data Persistence**: Data is stored in memory during the session
5. **Navigation**: You can always return to the previous menu by selecting `0`

## Troubleshooting

### "Student with ID already exists"
- Use a different student ID

### "Invalid email format"
- Ensure email follows the format: name@domain.com

### "Invalid course code format"
- Use format: 2-4 letters + 3-4 digits (e.g., CS101, MATH201)

### "Student is already enrolled in course"
- This student is already enrolled in this course
- Check enrollments using Reports menu

## Example Workflow

1. **View existing data**:
   - Go to Reports & Analytics → View All Students with Courses

2. **Add a new student**:
   - Student Management → Add Student
   - ID: S004, Name: "David Lee", Email: "david.lee@university.edu"

3. **Enroll in course**:
   - Enrollment Management → Enroll Student in Course
   - Student ID: S004, Course Code: CS101

4. **Assign grade**:
   - Enrollment Management → Assign Grade
   - Student ID: S004, Course Code: CS101, Grade: B+

5. **View transcript**:
   - Reports & Analytics → View Student Transcript
   - Student ID: S004

6. **View top students**:
   - Reports & Analytics → View Top Performing Students
   - Enter: 5 (to see top 5 students)

Enjoy using CEMS! 🎓

