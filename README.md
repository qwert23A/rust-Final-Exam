# Rust Final Exam – Student Information Management System

A basic console application written in **Rust** for the *CpE Competency Skills
Appraisal 1 – Final Examination (Test 1)*.

## Features

1. **Add Student** – Name, Student ID, and Course
2. **Display All Students** – lists every saved record
3. **Search by Student ID** – finds one student (case-insensitive)
4. **Exit** – closes the program

### Input handling
- Empty input is rejected and the user is asked again
- Duplicate Student IDs are not allowed
- Invalid menu choices show an error message instead of crashing

## Rust concepts used
- Variables (`let`, `let mut`) and data types (`String`, `Vec<Student>`, `Option<usize>`)
- `struct` for the student record
- Functions (each feature is its own function)
- Loops (`loop`, `for`) and conditionals (`match`, `if`)
- Borrowing (`&`, `&mut`) for safe data access

## How to run

1. Install Rust from <https://www.rust-lang.org/tools/install>
2. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/rust-final-exam.git
   cd rust-final-exam
   ```
3. Run the program:
   ```bash
   cargo run
   ```

## Sample session

```
==================================================
     STUDENT INFORMATION MANAGEMENT SYSTEM
==================================================

-------------------- MAIN MENU --------------------
  [1] Add Student
  [2] Display All Students
  [3] Search Student by ID
  [4] Exit
---------------------------------------------------
Enter your choice (1-4): 1

>> ADD STUDENT
  Enter name       : Juan Dela Cruz
  Enter student ID : 2024-0001
  Enter course     : BSCpE

  [OK] Student added successfully!
```

## Author
Name: _Your Name_ · Section: _Your Section_
