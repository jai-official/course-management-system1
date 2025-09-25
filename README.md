Campus Course & Records Manager (CCRM)
📌 Project Overview

Campus Course & Records Manager (CCRM) is a console-based Java SE application designed to help institutes manage students, courses, enrollments, grades, transcripts, and file operations.
It demonstrates core Java concepts, OOP principles, exception handling, I/O with NIO.2, Streams, Date/Time API, design patterns, and recursion utilities.

🎯 Features

Student Management

Add, update, deactivate, and list students.

Print student profiles and transcripts.

Course Management

Add, update, deactivate, and list courses.

Search and filter courses by instructor, department, or semester.

Enrollment & Grading

Enroll/unenroll students with credit limits.

Record marks, assign grades, compute GPA.

Generate transcript with toString() overrides.

File Operations

Import/export data using CSV/text files.

Backup course data with timestamped folders.

Recursive utilities (e.g., compute backup folder size).

CLI Workflow

Menu-driven console with loops, switches, break/continue, and labeled jumps.

Reports such as GPA distribution and top-performing students.

🏗️ Project Structure
edu.ccrm
 ├─ cli/        # Menu, input loop
 ├─ domain/     # Person, Student, Instructor, Course, Enrollment, Grade, Semester
 ├─ service/    # StudentService, CourseService, EnrollmentService, TranscriptService
 ├─ io/         # ImportExportService, BackupService
 ├─ util/       # Validators, Comparators, recursion utils
 └─ config/     # AppConfig (Singleton), Builders

⚙️ Setup & How to Run
Prerequisites

Java JDK 17+ (or compatible version)

Eclipse IDE (or any IDE of your choice)

Steps

Clone the repository:

git clone <your-repo-link>
cd CCRM


Compile and run using terminal:

javac -d bin src/edu/ccrm/Main.java
java -cp bin edu.ccrm.Main


Or import into Eclipse IDE:

File → New → Java Project → Import Source

Run edu.ccrm.Main

🕰️ Evolution of Java (Short Timeline)

1995: Java 1.0 released (Sun Microsystems).

2004: Java 5 introduced generics, annotations, enums.

2011: Java 7 introduced try-with-resources, NIO.2.

2014: Java 8 added lambdas, Streams, Date/Time API.

2017–2021: Modular system (Java 9), var (Java 10), switch expressions (Java 12+).

Present: Modern LTS versions like Java 17 & Java 21.

📊 Java Editions: ME vs SE vs EE
Edition	Purpose	Example Use Cases
Java ME (Micro Edition)	Lightweight edition for embedded/mobile devices	Smart cards, IoT
Java SE (Standard Edition)	Core Java platform	Desktop apps, CLI tools
Java EE (Enterprise Edition)	Enterprise-level distributed apps	Web apps, EJB, Servlets
🖥️ Java Architecture

JDK (Java Development Kit) → Tools for developing & compiling Java apps.

JRE (Java Runtime Environment) → Libraries & JVM to run apps.

JVM (Java Virtual Machine) → Executes Java bytecode on any platform.

Flow: Source Code (.java) → compiled by javac → Bytecode (.class) → executed by JVM → runs on OS.

🪟 Install & Configure Java on Windows

Download JDK from Oracle
.

Install and set JAVA_HOME in environment variables.

Verify installation:

java -version
javac -version

🚀 Eclipse IDE Setup

Install Eclipse IDE
.

Create new project → Campus Course & Records Manager.

Add package structure (edu.ccrm.*).

Add source files → Run Main.java.

📑 Assertions

Used for checking invariants like non-null IDs and credit limits.

Enable with:

java -ea -cp bin edu.ccrm.Main

🧪 Sample Demo Flow

AppConfig loads configuration.

CLI menu appears (students, courses, enrollments, grades, backups).

Perform enrollments and record grades.

Print student transcript.

Export data and run backup.

📝 Acknowledgements

Project designed as part of Programming in Java coursework.

References: Oracle Java Docs, official tutorials.