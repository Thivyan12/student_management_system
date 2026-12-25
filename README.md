# 🎓 Student Management System

A Java-based Student Management System developed using Java Swing to collect, display, edit, and store student information.

The application provides a graphical interface for entering student details, allows users to modify previously entered information, and generates a file containing the final student record.

---

## 📑 Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Key Features](#2-key-features)
- [3. Student Information Management](#3-student-information-management)
- [4. Technology Stack](#4-technology-stack)
- [5. System Architecture](#5-system-architecture)
- [6. Installation and Setup](#6-installation-and-setup)
- [7. Data Storage](#7-data-storage)

---

## 1. Project Overview

The Student Management System simplifies the process of collecting and maintaining individual student information.

Users can enter student details through a graphical form, review the submitted information, make corrections when required, and save the finalized record as a file in their local directory.

The project demonstrates the practical implementation of Java Swing, event-driven programming, user input handling, and file operations.

### Project Objectives

- Develop a graphical interface for collecting student information.
- Enable modification of previously entered details.
- Display updated information for confirmation.
- Store student records in locally generated files.
- Demonstrate Java GUI development and file handling.

---

## 2. Key Features

### 📝 Student Information Entry

- Graphical form for entering student information.
- Collects multiple student attributes.
- Submit functionality to process the entered information.

### ✏️ Edit Student Information

- Allows users to modify previously submitted information.
- Supports editing individual student attributes.
- Provides an opportunity to make multiple corrections.

### 📋 Updated Information Display

- Displays the corrected student information.
- Allows users to review the final details before saving.

### 📁 File-Based Data Storage

- Creates a file using a user-provided filename.
- Stores the finalized student information in the generated file.
- Uses Java file handling and `PrintWriter` for writing records.

---

## 3. Student Information Management

The application collects the following student details:

| Attribute | Description |
|---|---|
| Student Name | Name of the student |
| Roll Number | Student identification number |
| Date of Birth | Student's date of birth |
| Grade | Student's academic grade |
| Father Name | Father's name |
| Mother Name | Mother's name |
| Contact Number | Student's contact number |

The application allows users to review and modify these attributes before saving the final record.

---

## 4. Application Workflow

The application follows a straightforward student information management process.

1. **Enter Information:** The user enters student details through the Java Swing form.
2. **Submit Details:** The application processes the submitted information.
3. **Edit Information:** The user can choose whether any previously entered information needs correction.
4. **Update Details:** The selected attributes are modified.
5. **Review Information:** The application displays the updated student information.
6. **Save Record:** The user provides a filename, and the application stores the finalized information in that file.

---

## 5. Technology Stack

### Programming Language

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

### GUI Development

![Java Swing](https://img.shields.io/badge/Java_Swing-007396?style=for-the-badge&logo=java&logoColor=white)
![AWT](https://img.shields.io/badge/Java_AWT-5382A1?style=for-the-badge&logo=openjdk&logoColor=white)

### File Handling

![Java IO](https://img.shields.io/badge/Java_IO-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

### Development Tools

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 6. System Architecture

The application uses Java Swing for the graphical interface, Java event listeners to process user interactions, and Java I/O classes to store the finalized student information.

```mermaid
flowchart LR
    A[User] --> B[Java Swing Interface]

    B --> C[Student Information Input]

    C --> D[Submit Event]
    D --> E[Information Processing]

    E --> F{Edit Required?}

    F -->|Yes| G[Console-Based Editing]
    G --> H[Updated Student Details]

    F -->|No| I[Final Student Details]
    H --> I

    I --> J[Java File Handling]
    J --> K[PrintWriter]
    K --> L[Local File Storage]
```

---

### Source Code Overview

| Component | Responsibility |
|---|---|
| `student002` | Creates the student information form and handles the application workflow. |
| `Task2` | Contains the main method and starts the application. |
| Java Swing Components | Build the graphical interface and collect student information. |
| ActionListener | Handles the form submission event. |
| Java File API | Creates the output file. |
| PrintWriter | Writes student information into the file. |

---

## 8. Installation and Setup

### Prerequisites

- Java Development Kit (JDK 8 or later)
- Java compiler (`javac`)
- Java Runtime Environment

### 1. Clone the Repository

```bash
git clone https://github.com/Thivyan12/student_management_system.git
```

### 2. Navigate to the Project Directory

```bash
cd student_management_system
```

### 3. Compile the Java Program

```bash
javac code.java
```

### 4. Run the Application

```bash
java Task2
```

The Java Swing student information form will open.

---

## 9. Data Storage

The application uses local file-based storage instead of an external database.

### Storage Workflow

- The user provides a filename.
- The application checks whether the file already exists.
- If the file does not exist, it creates a new file.
- Student information is written into the file using `PrintWriter`.
- The file is saved in the application's current working directory.

### Example Output

```text
Name: John
RollNo: 101
D.O.B: 15/08/2005
Grade: A
Father Name: David
Mother Name: Mary
Contact No: 9876543210
```

The values above are illustrative examples of the output format.

---

<p align="center">
  <b>Built with Java and Java Swing.</b>
  <br><br>
  Developed by <a href="https://github.com/Thivyan12">Thivyan12</a>
</p>
