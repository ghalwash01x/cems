# CEMS - Testing Scenarios

## 🧪 Comprehensive Testing Guide

This document provides step-by-step testing scenarios to verify all features of the Course Enrollment Management System.

---

## 📋 Prerequisites

Start the application:
```bash
dart run bin/main.dart
```

The application comes with sample data:
- 3 students (S001, S002, S003)
- 3 courses (CS101, MATH201, ENG102)
- 5 enrollments with grades

---

## 1️⃣ Student Management Tests

### Test 1.1: View All Students
**Objective**: Verify student list display

**Steps:**
1. Main Menu → `1` (Student Management)
2. Select `2` (View All Students)

**Expected Result:**
- Table showing all 3 students
- Displays ID, Name, Email, GPA, Course count
- Formatted table with proper alignment

---

### Test 1.2: Add Valid Student
**Objective**: Successfully add a new student

**Steps:**
1. Student Management → `1` (Add Student)
2. Enter:
   - ID: `S004`
   - Name: `David Lee`
   - Email: `david.lee@university.edu`
   - Phone: `555-0104`

**Expected Result:**
- ✓ Success message
- Student details displayed in formatted box
- GPA shown as 0.00 (no enrollments yet)

---

### Test 1.3: Add Duplicate Student ID
**Objective**: Verify duplicate ID prevention

**Steps:**
1. Student Management → `1` (Add Student)
2. Enter ID: `S001` (existing)
3. Enter any other data

**Expected Result:**
- ✗ Error message: "Student with ID S001 already exists"
- Student not added

---

### Test 1.4: Add Duplicate Email
**Objective**: Verify duplicate email prevention

**Steps:**
1. Student Management → `1` (Add Student)
2. Enter:
   - ID: `S005`
   - Name: `Eve Wilson`
   - Email: `alice.johnson@university.edu` (existing)

**Expected Result:**
- ✗ Error message: "Student with email alice.johnson@university.edu already exists"
- Student not added

---

### Test 1.5: Add Invalid Email
**Objective**: Verify email validation

**Steps:**
1. Student Management → `1` (Add Student)
2. Enter:
   - ID: `S006`
   - Name: `Frank Brown`
   - Email: `invalid-email` (no @ or domain)

**Expected Result:**
- ✗ Error message: "Invalid email format"
- Student not added

---

### Test 1.6: Update Student Information
**Objective**: Successfully update student details

**Steps:**
1. Student Management → `4` (Update Student)
2. Enter ID: `S004` (the one we added)
3. Current information displayed
4. Enter new values:
   - Name: (press Enter to skip)
   - Email: `d.lee@university.edu`
   - Phone: `555-9999`

**Expected Result:**
- ✓ Success message
- Email and phone updated
- Name unchanged

---

### Test 1.7: Search Students by Name
**Objective**: Verify search functionality

**Steps:**
1. Student Management → back to Main Menu
2. Main Menu → `5` (Search)
3. Select `1` (Search Students by Name)
4. Enter: `john`

**Expected Result:**
- Found 1 student: Alice Johnson
- Partial match works (case-insensitive)

---

### Test 1.8: Sort Students by Name
**Objective**: Verify alphabetical sorting

**Steps:**
1. Student Management → `6` (Sort Students by Name)

**Expected Result:**
- Students listed alphabetically by name
- Alice → Bob → Charlie → David

---

### Test 1.9: Sort Students by GPA
**Objective**: Verify GPA sorting

**Steps:**
1. Student Management → `7` (Sort Students by GPA)

**Expected Result:**
- Students sorted by GPA (highest first)
- Color-coded GPAs:
  - Green: ≥3.5
  - Cyan: ≥3.0
  - Yellow: ≥2.0
  - Red: <2.0

---

### Test 1.10: View Student Details
**Objective**: View detailed student information

**Steps:**
1. Student Management → `3` (View Student Details)
2. Enter ID: `S001`

**Expected Result:**
- Detailed student information
- All enrolled courses with grades
- Color-coded grades
- Total credits and GPA

---

### Test 1.11: Delete Student
**Objective**: Successfully delete a student

**Steps:**
1. Student Management → `5` (Delete Student)
2. Enter ID: `S004` (David Lee)
3. Confirm: `yes`

**Expected Result:**
- ✓ Success message
- Student removed from system
- If student had enrollments, they're also removed

---

## 2️⃣ Course Management Tests

### Test 2.1: View All Courses
**Objective**: Verify course list display

**Steps:**
1. Main Menu → `2` (Course Management)
2. Select `2` (View All Courses)

**Expected Result:**
- Table showing all courses
- Code, Name, Credits, Enrolled count, Average grade
- Formatted table

---

### Test 2.2: Add Valid Course
**Objective**: Successfully add a new course

**Steps:**
1. Course Management → `1` (Add Course)
2. Enter:
   - Code: `PHY301`
   - Name: `Physics III`
   - Credits: `4`

**Expected Result:**
- ✓ Success message
- Course details displayed
- Code automatically uppercased

---

### Test 2.3: Add Invalid Course Code
**Objective**: Verify course code format validation

**Steps:**
1. Course Management → `1` (Add Course)
2. Enter:
   - Code: `INVALID123ABC` (too long)

**Expected Result:**
- ✗ Error message: "Invalid course code format"
- Course not added

**Try these invalid formats:**
- `CS1` (too few digits)
- `C101` (too few letters)
- `CS` (no digits)
- `123` (no letters)

---

### Test 2.4: Add Invalid Credit Hours
**Objective**: Verify credit hours validation

**Steps:**
1. Course Management → `1` (Add Course)
2. Enter:
   - Code: `BIO101`
   - Name: `Biology`
   - Credits: `7` (exceeds max)

**Expected Result:**
- ✗ Error message: "Credit hours must be between 1 and 6"
- Course not added

**Try:**
- Credits: `0` (below min)
- Credits: `10` (above max)

---

### Test 2.5: Add Duplicate Course Code
**Objective**: Verify duplicate course code prevention

**Steps:**
1. Course Management → `1` (Add Course)
2. Enter Code: `CS101` (existing)

**Expected Result:**
- ✗ Error message: "Course with code CS101 already exists"
- Course not added

---

### Test 2.6: Update Course
**Objective**: Successfully update course details

**Steps:**
1. Course Management → `4` (Update Course)
2. Enter Code: `PHY301`
3. Enter:
   - Name: `Advanced Physics`
   - Credits: (press Enter to skip)

**Expected Result:**
- ✓ Success message
- Name updated, credits unchanged

---

### Test 2.7: Search Courses
**Objective**: Verify course search

**Steps:**
1. Main Menu → `5` (Search)
2. Select `2` (Search Courses)
3. Enter: `calc` or `MATH`

**Expected Result:**
- Found courses containing search term
- Searches in both code and name

---

### Test 2.8: View Course Details (Roster)
**Objective**: View course roster

**Steps:**
1. Course Management → `3` (View Course Details)
2. Enter Code: `CS101`

**Expected Result:**
- Course information
- List of enrolled students
- Student IDs, names, grades, emails
- Formatted table

---

### Test 2.9: Delete Course
**Objective**: Successfully delete a course

**Steps:**
1. Course Management → `5` (Delete Course)
2. Enter Code: `PHY301`
3. Confirm: `yes`

**Expected Result:**
- ✓ Success message
- Course removed
- Associated enrollments removed

---

## 3️⃣ Enrollment Management Tests

### Test 3.1: Enroll Student in Course
**Objective**: Successfully enroll a student

**Steps:**
1. Add a new student (if you deleted S004):
   - ID: `S004`, Name: `David Lee`, Email: `david@uni.edu`
2. Main Menu → `3` (Enrollment Management)
3. Select `1` (Enroll Student in Course)
4. Enter:
   - Student ID: `S004`
   - Course Code: `CS101`

**Expected Result:**
- ✓ Success message
- Enrollment details displayed
- Enrollment date recorded

---

### Test 3.2: Prevent Duplicate Enrollment
**Objective**: Verify duplicate enrollment prevention

**Steps:**
1. Enrollment Management → `1` (Enroll Student in Course)
2. Enter:
   - Student ID: `S001` (already in CS101)
   - Course Code: `CS101`

**Expected Result:**
- ✗ Error message: "Alice Johnson is already enrolled in Introduction to Computer Science"
- Enrollment not created

---

### Test 3.3: Enroll Non-existent Student
**Objective**: Verify student existence check

**Steps:**
1. Enrollment Management → `1` (Enroll Student in Course)
2. Enter:
   - Student ID: `S999` (doesn't exist)
   - Course Code: `CS101`

**Expected Result:**
- ✗ Error message: "Student with ID S999 not found"

---

### Test 3.4: Enroll in Non-existent Course
**Objective**: Verify course existence check

**Steps:**
1. Enrollment Management → `1` (Enroll Student in Course)
2. Enter:
   - Student ID: `S004`
   - Course Code: `FAKE999` (doesn't exist)

**Expected Result:**
- ✗ Error message: "Course with code FAKE999 not found"

---

### Test 3.5: Assign Valid Grade
**Objective**: Successfully assign a grade

**Steps:**
1. Enrollment Management → `2` (Assign Grade)
2. Enter:
   - Student ID: `S004`
   - Course Code: `CS101`
3. Grade options displayed
4. Enter Grade: `B+`

**Expected Result:**
- ✓ Success message
- Grade displayed in color (cyan for B+)
- GPA automatically recalculated

**Try all grades:**
- `A+`, `A`, `A-` (green, 4.0 - 3.7)
- `B+`, `B`, `B-` (cyan, 3.3 - 2.7)
- `C+`, `C`, `C-` (yellow, 2.3 - 1.7)
- `D+`, `D` (magenta, 1.3 - 1.0)
- `F` (red, 0.0)

---

### Test 3.6: Assign Invalid Grade
**Objective**: Verify grade validation

**Steps:**
1. Enrollment Management → `2` (Assign Grade)
2. Enter:
   - Student ID: `S004`
   - Course Code: `CS101`
3. Enter Grade: `Z` (invalid)

**Expected Result:**
- ✗ Error message: "Invalid grade. Please use A+, A, A-, B+, B, B-, C+, C, C-, D+, D, or F"

---

### Test 3.7: Assign Grade to Non-enrollment
**Objective**: Verify enrollment existence

**Steps:**
1. Enrollment Management → `2` (Assign Grade)
2. Enter:
   - Student ID: `S004`
   - Course Code: `MATH201` (S004 not enrolled)

**Expected Result:**
- ✗ Error message: "David Lee is not enrolled in Calculus II"

---

### Test 3.8: Update Existing Grade
**Objective**: Successfully update a grade

**Steps:**
1. Enrollment Management → `3` (Update Grade)
2. Enter:
   - Student ID: `S001`
   - Course Code: `CS101`
3. Current grade displayed (A)
4. Enter new grade: `A-`

**Expected Result:**
- ✓ Success message
- Grade updated from A to A-
- GPA recalculated

---

### Test 3.9: Drop Course
**Objective**: Successfully drop a course

**Steps:**
1. Enrollment Management → `4` (Drop Course)
2. Enter:
   - Student ID: `S004`
   - Course Code: `CS101`
3. Confirm: `yes`

**Expected Result:**
- ✓ Success message
- Enrollment removed
- Student's GPA updated
- Course enrollment count decreased

---

## 4️⃣ Reports & Analytics Tests

### Test 4.1: View All Students with Courses
**Objective**: Comprehensive student-course report

**Steps:**
1. Main Menu → `4` (Reports & Analytics)
2. Select `1` (View All Students with Courses)

**Expected Result:**
- All students listed with detailed info
- Each student's enrolled courses
- Grades displayed (color-coded)
- GPA and credit hours shown

---

### Test 4.2: View Course Roster
**Objective**: Course-specific student list

**Steps:**
1. Reports & Analytics → `2` (View Course Roster)
2. Enter Code: `CS101`

**Expected Result:**
- Course details
- All enrolled students
- Student grades
- Formatted table

---

### Test 4.3: View All Courses with Statistics
**Objective**: Course overview report

**Steps:**
1. Reports & Analytics → `3` (View All Courses with Statistics)

**Expected Result:**
- All courses in table format
- Enrollment count per course
- Average grade per course
- Credit hours

---

### Test 4.4: View Grade Distribution
**Objective**: Grade breakdown for a course

**Steps:**
1. Reports & Analytics → `4` (View Grade Distribution)
2. Enter Code: `CS101`

**Expected Result:**
- Grade distribution chart
- Count and percentage for each grade
- Visual bar representation
- Color-coded grades
- Average grade calculated

---

### Test 4.5: View Top Performing Students
**Objective**: Student ranking by GPA

**Steps:**
1. Reports & Analytics → `5` (View Top Performing Students)
2. Enter limit: `5`

**Expected Result:**
- Top 5 students ranked
- Sorted by GPA (highest first)
- Color-coded GPAs
- Total credits shown
- Only students with grades included

---

### Test 4.6: View Student Transcript
**Objective**: Individual student academic record

**Steps:**
1. Reports & Analytics → `6` (View Student Transcript)
2. Enter ID: `S001`

**Expected Result:**
- Complete student information
- All courses with grades
- Color-coded grades
- Total credits
- Cumulative GPA
- Formatted transcript layout

---

### Test 4.7: View System Statistics
**Objective**: Overall system metrics

**Steps:**
1. Reports & Analytics → `7` (View System Statistics)

**Expected Result:**
- Total students count
- Total courses count
- Total enrollments count
- Average enrollments per student
- Average students per course
- Color-coded numbers

---

## 5️⃣ Edge Case Tests

### Test 5.1: Empty Results
**Objective**: Handle empty lists gracefully

**Steps:**
1. Create new student: `S010`
2. View student details for `S010`

**Expected Result:**
- Student info shown
- Message: "No enrollments yet"
- GPA: 0.00
- No errors

---

### Test 5.2: No Grades Assigned
**Objective**: Handle ungraded enrollments

**Steps:**
1. Enroll `S010` in `MATH201`
2. View student transcript for `S010`

**Expected Result:**
- Enrollment shown
- Grade: "In Progress" or "Not graded"
- GPA: 0.00 (no graded courses)

---

### Test 5.3: Special Characters in Name
**Objective**: Handle special characters

**Steps:**
1. Add student with name: `O'Brien, Mary-Jane`

**Expected Result:**
- Student added successfully
- Name stored and displayed correctly

---

### Test 5.4: Case Insensitivity
**Objective**: Verify case handling

**Steps:**
1. Search for course: `cs101` (lowercase)
2. Enroll in course: `cs101` (lowercase)

**Expected Result:**
- Course found (CS101)
- Enrollment works
- System normalizes to uppercase

---

### Test 5.5: Long Names
**Objective**: Handle long strings

**Steps:**
1. Add student with very long name
2. Add course with very long name

**Expected Result:**
- Data stored correctly
- Display formatting maintained (may truncate in tables)

---

## 6️⃣ Integration Tests

### Test 6.1: Complete Student Lifecycle
**Objective**: Test full workflow

**Steps:**
1. Add student `S100`
2. Enroll in `CS101` and `MATH201`
3. Assign grades: `A` and `B+`
4. View transcript (should show GPA ~3.7)
5. Update one grade to `A-`
6. View transcript (GPA should change)
7. Drop one course
8. View transcript (GPA recalculated)
9. Delete student

**Expected Result:**
- All operations succeed
- GPA updates correctly at each step
- Cascade deletion works

---

### Test 6.2: Course Deletion Impact
**Objective**: Verify cascade on course deletion

**Steps:**
1. Note enrollment count for `ENG102`
2. Delete course `ENG102`
3. View students who were enrolled

**Expected Result:**
- Course deleted
- Students' enrollments updated
- GPAs recalculated without that course

---

### Test 6.3: Bulk Operations
**Objective**: Test system with many operations

**Steps:**
1. Add 10 new students
2. Add 5 new courses
3. Enroll each student in 3-4 courses
4. Assign random grades
5. Run all reports

**Expected Result:**
- System handles volume
- Reports generate correctly
- Sorting works
- Search works

---

## 7️⃣ Data Validation Tests

### Test 7.1: Phone Number Formats
**Objective**: Verify flexible phone validation

**Try these formats:**
- `555-0101` ✓
- `(555) 123-4567` ✓
- `+1-555-123-4567` ✓
- `5551234567` ✓
- `abc` ✗
- `123` ✗

---

### Test 7.2: Email Formats
**Try these:**
- `user@domain.com` ✓
- `user.name@domain.co.uk` ✓
- `user+tag@domain.com` ✓
- `@domain.com` ✗
- `user@` ✗
- `userdomain.com` ✗
- `user name@domain.com` ✗

---

### Test 7.3: Course Codes
**Try these:**
- `CS101` ✓
- `MATH2015` ✓
- `ENG102` ✓
- `C101` ✗ (too few letters)
- `CS1` ✗ (too few digits)
- `CSMATH101` ✗ (too many letters)

---

## 8️⃣ GPA Calculation Tests

### Test 8.1: Simple GPA
**Objective**: Verify basic GPA calculation

**Setup:**
- Student in 2 courses, 3 credits each
- Grade A (4.0) in both

**Expected GPA:** 4.0

---

### Test 8.2: Weighted GPA
**Objective**: Verify credit-weighted GPA

**Setup:**
- Course 1: 4 credits, A (4.0) → 16 points
- Course 2: 3 credits, B (3.0) → 9 points
- Total: 25 points / 7 credits

**Expected GPA:** 3.57

---

### Test 8.3: With Failing Grade
**Objective**: Verify F grade impact

**Setup:**
- Course 1: 3 credits, A (4.0) → 12 points
- Course 2: 3 credits, F (0.0) → 0 points
- Total: 12 points / 6 credits

**Expected GPA:** 2.0

---

## ✅ Test Checklist

Use this checklist to track testing progress:

**Student Management:**
- [ ] Add valid student
- [ ] Add duplicate ID
- [ ] Add duplicate email
- [ ] Add invalid email
- [ ] Update student
- [ ] Delete student
- [ ] Search students
- [ ] Sort by name
- [ ] Sort by GPA
- [ ] View details

**Course Management:**
- [ ] Add valid course
- [ ] Add invalid code
- [ ] Add duplicate code
- [ ] Add invalid credits
- [ ] Update course
- [ ] Delete course
- [ ] Search courses
- [ ] View roster

**Enrollment Management:**
- [ ] Enroll student
- [ ] Prevent duplicate enrollment
- [ ] Validate student existence
- [ ] Validate course existence
- [ ] Assign grade (all types)
- [ ] Update grade
- [ ] Drop course
- [ ] Invalid grade validation

**Reports:**
- [ ] All students with courses
- [ ] Course roster
- [ ] All courses with stats
- [ ] Grade distribution
- [ ] Top students
- [ ] Student transcript
- [ ] System statistics

**Edge Cases:**
- [ ] Empty results
- [ ] Ungraded enrollments
- [ ] Special characters
- [ ] Case insensitivity
- [ ] Long strings

**GPA Calculations:**
- [ ] Simple GPA
- [ ] Weighted GPA
- [ ] With F grade
- [ ] After grade update
- [ ] After course drop

---

## 🎯 Expected Behavior Summary

### ✅ Should Work
- All valid inputs within specifications
- Case-insensitive searches
- Partial name/code matches
- Grade updates
- Cascade deletions
- Multiple enrollments per student
- GPA auto-calculation

### ⚠️ Should Prevent
- Duplicate IDs, emails, course codes
- Invalid email formats
- Invalid course code formats
- Credit hours outside 1-6 range
- Duplicate enrollments
- Grading non-enrolled students
- Invalid grade values

### 🎨 Should Display
- Color-coded grades
- Formatted tables
- Clear error messages
- Success confirmations
- Detailed information in reports

---

Happy Testing! 🧪

