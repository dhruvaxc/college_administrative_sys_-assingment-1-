=======================================================
  University Course Registration System — Assignment 1
=======================================================

Student Name  : Your Name
Student ID    : Your ID
Course        : Advanced Programming (CSE201)
Institution   : SVNIT, Surat

=======================================================
  How to Run the Project
=======================================================

1. Open Eclipse IDE
2. Import the project:
   File → Import → General → Existing Projects into Workspace
3. Select the project folder
4. Click Finish
5. Open src/com/uni/registration/Main.java
6. Right-click → Run As → Java Application
7. The application will start in the Eclipse console

-------------------------------------------------------
Demo Credentials
-------------------------------------------------------

Admin
   Email    : admin@uni.edu
   Password : admin123

Professor 1 — Mr Patel (AI department)
   Email    : prof1@uni.edu
   Password : prof123

Professor 2 — Mr Dixit (CS department)
   Email    : prof2@uni.edu
   Password : prof123

Student 1 — Dhruva (AI branch)
   Email              : student1@uni.edu
   Password           : stu123
   Registered Courses : C001, C004

Student 2 — Rahul (CS branch)
   Email              : student2@uni.edu
   Password           : stu123
   Registered Courses : C001, C002

Student 3 — Amit (AI branch)
   Email              : student3@uni.edu
   Password           : stu123
   Registered Courses : C002, C004

=======================================================
  Project Structure
=======================================================

src/
└── com/uni/registration/
    ├── Main.java
    ├── interfaces/
    │   └── IUser.java
    ├── model/
    │   ├── User.java
    │   ├── Student.java
    │   ├── Professor.java
    │   ├── Admin.java
    │   ├── Course.java
    │   └── Complaint.java
    ├── repository/
    │   └── DataStore.java
    ├── services/
    │   ├── StudentServices.java
    │   ├── ProfessorServices.java
    │   ├── AdminServices.java
    │   └── CourseServices.java
    └── ui/
        ├── MainMenu.java
        ├── StudentMenu.java
        ├── ProfessorMenu.java
        └── AdminMenu.java

=======================================================
  OOP Concepts Used
=======================================================

-------------------------------------------------------
1. Abstraction
-------------------------------------------------------
   Class    : User.java
   Details  : User is an abstract class that defines
              the abstract method getRole() which every
              subclass must implement.
              It hides implementation details from
              the outside world.
              No object of User can be created directly.

-------------------------------------------------------
2. Inheritance
-------------------------------------------------------
   Classes  : Student, Professor, Admin extend User
   Details  : All subclasses inherit login() and
              logout() from User without rewriting them.
              Code reuse is achieved across all
              user types.
              Any new user type can be added simply
              by extending User.

-------------------------------------------------------
3. Polymorphism
-------------------------------------------------------
   Method   : getRole()
   Details  : Overridden in every subclass.
              Student    → returns "STUDENT"
              Professor  → returns "PROFESSOR"
              Admin      → returns "ADMIN"
              Same method name, different behaviour
              per class.
              Used in MainMenu to decide which
              menu to show after login.

-------------------------------------------------------
4. Encapsulation
-------------------------------------------------------
   Details  : All fields in every class are private.
              Every field has its own dedicated
              getter and setter.
              Data cannot be accessed or modified
              directly from outside the class.
              Business logic is hidden inside
              service classes.

-------------------------------------------------------
5. Interface
-------------------------------------------------------
   Interface : IUser.java
   Methods   : login(), logout(), getRole()
   Details   : User implements IUser.
               Ensures all user types follow
               the same contract.
               Any class implementing IUser must
               provide all three methods.

-------------------------------------------------------
6. Singleton Design Pattern
-------------------------------------------------------
   Class    : DataStore.java
   Details  : Only one instance of DataStore exists
              in the entire application.
              All services share the same data
              via getInstance().
              Private constructor prevents external
              instantiation.
              Guarantees data consistency across
              all service classes.

=======================================================
  Layered Architecture
=======================================================

   The project follows a strict layered architecture:

   UI Layer (ui/)
      Handles only menu display and user input.
      Never contains business logic.
      Passes user input to service layer.

   Service Layer (services/)
      Contains all business logic.
      Validates data before saving.
      Calls repository layer to access data.

   Repository Layer (repository/)
      Acts as an in-memory database.
      Stores and retrieves all data.
      No business logic present here.

   Model Layer (model/)
      Plain data classes only.
      Contains fields, getters, setters, toString.
      No business logic present here.

   Interface Layer (interfaces/)
      Defines contracts for user types.
      Ensures consistent behaviour across
      all user implementations.

=======================================================
  Student Functionalities
=======================================================

   1. View Available Courses
      Displays all courses available for the
      student's current semester including course
      code, title, professor, credits and timings.

   2. Register for Courses
      Student selects a course from the available
      list for their current semester.
      Checks performed before registration:
         - Course exists
         - Course is for student's current semester
         - Student not already registered
         - Credit limit of 20 not exceeded
         - All prerequisites completed
         - Enrollment limit not reached

   3. View Schedule
      Displays the student's weekly schedule
      including timings, location and professor
      for each registered course.

   4. Track Academic Progress
      Displays grades for completed courses.
      Calculates SGPA for a given semester.
      Calculates CGPA across all semesters.
      GPA calculated only after semester
      is marked complete by admin.

   5. Drop a Course
      Student can drop any registered course
      in the current semester.

   6. Submit Complaints
      Student can submit a complaint with
      a description.
      Student can view status of all their
      complaints — PENDING or RESOLVED.

=======================================================
  Professor Functionalities
=======================================================

   1. Manage Courses
      View all assigned courses with full details.
      Update the following course details:
         - Syllabus
         - Timings
         - Office hours
         - Enrollment limit
      Note: Professors can only read and update
      courses. Adding and deleting is handled
      by admin only.

   2. View Enrolled Students
      View list of all students enrolled
      in their courses including student ID,
      name, email, semester and credits.

   3. Assign Grades
      Assign a numeric grade (0.0 to 10.0)
      to any student enrolled in their course.

=======================================================
  Administrator Functionalities
=======================================================

   1. Manage Course Catalog
      View all courses in the system.
      Add new courses with full details.
      Delete existing courses.

   2. Manage Student Records
      View all student records.
      Update student personal information.
      Assign grades to students.
      Mark a student's semester as complete
      once all grades are assigned.

   3. Assign Professors to Courses
      View all courses and professors.
      Assign any professor to any course.

   4. Handle Complaints
      View all complaints.
      Filter complaints by status:
         - PENDING
         - RESOLVED
      Resolve complaints with resolution details.

=======================================================
  Assumptions Made
=======================================================

   1. Credit limit per semester is fixed at 20.
   2. Courses can only be 2 or 4 credits.
   3. A semester is completed only when admin
      assigns grades to all registered courses
      and marks it complete.
   4. Admin account is fixed — only one admin
      exists and cannot be created via signup.
   5. Prerequisites are stored as course codes
      and checked against the student completed
      courses list.
   6. In a production environment DataStore
      would be replaced with a relational
      database using JDBC.
   7. There is no add/drop deadline implemented —
      students can drop courses at any time
      during the semester.
   8. Students must start from semester 1 and
      can only move to the next semester after
      admin marks the current one complete.

=======================================================
  Feature Demonstration Guide
=======================================================

-------------------------------------------------------
Student Features
-------------------------------------------------------
   1. Login with student1@uni.edu / stu123
   2. View available courses for semester 1
   3. Register for a new course
   4. View your updated schedule
   5. Drop a registered course
   6. Submit a complaint
   7. View complaint status
   8. Track academic progress and view GPA

-------------------------------------------------------
Professor Features
-------------------------------------------------------
   1. Login with prof1@uni.edu / prof123
   2. View all assigned courses
   3. Update syllabus of a course
   4. Update timings of a course
   5. View enrolled students in a course
   6. Assign a grade to a student

-------------------------------------------------------
Admin Features
-------------------------------------------------------
   1. Login with admin@uni.edu / admin123
   2. View all courses in the catalog
   3. Add a new course
   4. Delete an existing course
   5. Assign a professor to a course
   6. View all student records
   7. Update a student's personal information
   8. Assign a grade to a student
   9. Complete a student's semester
  10. View all complaints
  11. Filter complaints by status
  12. Resolve a complaint

=======================================================
