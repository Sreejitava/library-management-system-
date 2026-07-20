# Mini Library Management System

A simple Java-based library management system demonstrating package structure, book and user models, basic search, and lending operations.

## Project Structure

- `Client.java` - Application entry point in the `lms` package.
- `LMS.java` - Library management class in the `lms` package.
- `lms/interfaces/lendable.java` - Lendable interface.
- `lms/model/Book.java` - Abstract base class for books.
- `lms/model/Novel.java` - Novel book implementation.
- `lms/model/TextBook.java` - Textbook implementation.
- `lms/model/User.java` - Base user class.
- `lms/model/Member.java` - Member user type.
- `lms/model/Employee.java` - Employee user type.

## Requirements

- Java 21 JDK
- `javac` and `java` available on the PATH

## Build and Run

From the project root:

```powershell
javac -d . *.java lms\*.java lms\interfaces\*.java lms\model\*.java
java lms.Client
```

> Important: `Client.java` is declared in package `lms`, so the application must be executed as `java lms.Client` from the project root.

## Expected Output

The application prints:

- All books in inventory
- Search results for books matching `Java`
- User dashboards for a member and employee
- A lending test with availability output

## Notes

- If you see `UnsupportedClassVersionError`, recompile all sources with the current JDK and run them with the same Java version.
- If a file is renamed or moved, ensure the package declaration matches the directory layout.
