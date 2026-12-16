# Student Management System

This Java 17 web application uses Javalin to manage student records, courses and attendance. It stores records in CSV files in the project's `data/` folder.

## Features

- Add, list, update and delete student records, or look up a student by ID.
- Manage courses and their offerings by semester, academic year and section.
- Enroll students in course offerings and view enrollments.
- Create attendance sessions, record attendance and view a summary for each student.

## Run locally

1. Install JDK 17 and open the nested `student-management-system/` folder containing `pom.xml` as a Maven project in your IDE.
2. Let Maven load the dependencies. Set the working directory to the folder containing `pom.xml`.
3. Run the main method in `com.pratham.mis.App`.
4. Open [http://localhost:8080](http://localhost:8080) in your browser.

On startup, the app creates any missing CSV files with column headers. To try the student API, open [GET /api/students](http://localhost:8080/api/students) while the server is running.
