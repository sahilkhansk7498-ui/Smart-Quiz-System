# A PROJECT REPORT

## ON

## ONLINE QUIZ SYSTEM WITH AI-ASSISTED QUIZ GENERATION

### Submitted by

**[STUDENT NAME]**  
**[ENROLLMENT NUMBER]**

### Under the Guidance of

**[FACULTY MENTOR NAME]**  
**[DESIGNATION]**  
**School of Engineering**







**MARCH 2026**

**P P SAVANI SCHOOL OF ENGINEERING**  
**P P SAVANI UNIVERSITY**  
**NH No. 8, Village: Dhamdod, Ta. Mangrol, Near Kosamba, Surat - 394125, Gujarat**

---

# CERTIFICATE

This is to certify that the Project Report entitled **“Online Quiz System with AI-Assisted Quiz Generation”** submitted by **[Student Name] ([Enrollment Number])** to **P P Savani University** in partial fulfilment of the requirements for the award of the degree is a bonafide record of work carried out by the student under my guidance and supervision.

This is to further certify that the work presented in this report is original and has not been submitted, either in full or in part, to any other institute or university for the award of any degree, diploma, or title.

**Sign of Faculty Mentor:** __________________________

**Name of Faculty Mentor:** __________________________

**Date:** __________________________

---

# ACKNOWLEDGEMENT

I would like to express my sincere gratitude to **[Faculty Mentor Name]**, **[Designation]**, School of Engineering, P P Savani University, for constant guidance, encouragement, and valuable suggestions throughout the development of this project. Their continuous support helped me understand the practical and academic aspects of software project development in a better and more structured way.

I also extend my thanks to all the faculty members of the School of Engineering for their support and motivation during the course of this work. I am grateful to the Dean and the University for providing the opportunity to undertake this project as a part of the academic curriculum.

I would also like to thank my friends and classmates who supported me during development, testing, and review of the system.

Finally, I express my heartfelt gratitude to my family for their encouragement and support throughout the completion of this work.

**Name of Student:** [Student Name]  
**Enrollment Number:** [Enrollment Number]

---

# ABSTRACT

The **Online Quiz System with AI-Assisted Quiz Generation** is a web-based software application designed to simplify the process of quiz creation, quiz conduction, result evaluation, and performance analysis in an academic environment. The system provides separate interfaces for faculty members and students. Faculty members can create quizzes manually, generate quiz content using AI, review quiz questions, and monitor student performance through result and analytics dashboards. Students can register, log in, attempt quizzes, and view their score history through a simple and responsive interface.

The project is implemented using **React and Vite** for the frontend, **PHP** for backend processing, and **MySQL** as the database management system. The frontend offers a modern user interface with dashboards, forms, quiz screens, and progress tracking. The backend handles authentication, quiz management, question storage, result saving, and analytics retrieval. In addition, the project supports classroom demonstration and external access through temporary tunnel-based hosting.

The main aim of the project is to provide a digital, efficient, and easy-to-use quiz management system that reduces manual effort and supports fast academic assessments. The AI-assisted quiz generation feature further improves usability by enabling faculty members to generate question sets quickly for practice tests and classroom trials.

This project demonstrates the practical application of software engineering concepts such as system analysis, feasibility study, requirement specification, modular development, database design, coding standards, testing, security consideration, and deployment support.

---

# TABLE OF CONTENTS

1. Introduction and Objectives  
2. System Analysis  
3. System Design  
4. Coding  
5. Standardization of Coding  
6. Testing  
7. System Security Measures  
8. Cost Estimation of the Project  
9. Reports  
10. Future Scope and Further Enhancement  
11. Bibliography  
12. Appendices  
13. Glossary

Note: In the final Word document, page numbers should be inserted properly after formatting.

---

# 1. INTRODUCTION AND OBJECTIVES

## 1.1 Introduction

In the present digital era, educational institutions are increasingly adopting online systems for teaching, learning, and evaluation. Traditional quiz and examination processes involve manual preparation of question papers, physical distribution, monitoring, checking, and report generation. These steps consume time, require significant effort, and often delay academic feedback.

To address these limitations, an online platform is required that can help faculty members create quizzes efficiently and allow students to participate in assessments from any compatible device. The proposed **Online Quiz System with AI-Assisted Quiz Generation** has been developed to satisfy this requirement. The system supports both faculty and student workflows through role-based interfaces and enables faster quiz management and evaluation in a structured way.

The project is designed as a web-based system in which faculty members can create quizzes, add questions, generate questions using AI, and review student performance. Students can register, access the quiz library, attempt quizzes, and view their scores. The project is especially useful for internal tests, quick classroom assessments, and academic demonstrations.

## 1.2 Objectives

The primary objectives of the project are as follows:

1. To develop a web-based quiz management platform for students and faculty members.
2. To provide separate login and dashboard facilities for student and faculty users.
3. To enable faculty members to create quizzes manually with title, duration, and multiple-choice questions.
4. To provide AI-assisted quiz generation for faster preparation of question sets.
5. To allow students to attempt quizzes through a simple and interactive interface.
6. To automatically save and display student scores.
7. To provide faculty-side result reports and analytics.
8. To reduce the manual effort involved in quiz creation, conduction, and evaluation.
9. To make the project suitable for classroom trial hosting and practical academic use.

---

# 2. SYSTEM ANALYSIS

## 2.1 Identification of Need

Educational institutions require a system that can simplify quiz preparation, conduct assessments efficiently, and generate results quickly. In many cases, manual quiz methods are still used, which create delays and increase faculty workload. There is also a growing need to conduct quick assessments using digital tools during classroom sessions and internal evaluations.

The need for this project was identified from the following problems:

- Manual quiz preparation requires significant time and repeated effort.
- Result calculation and record maintenance are tedious when performed manually.
- Students do not receive quick performance feedback.
- Faculty members need a centralized way to view quiz attempts and analytics.
- Quick quiz creation is difficult without a question bank or automated assistance.

The proposed system addresses these needs by providing an integrated quiz platform with AI-assisted generation support.

## 2.2 Preliminary Investigation

The preliminary investigation focused on identifying the target users, required modules, and technical environment necessary to build the system.

### Target Users

- Faculty members
- Students

### Major Functional Areas

- User registration and login
- Faculty quiz creation
- AI-generated quiz preparation
- Student quiz participation
- Result storage
- Analytics and reporting

### Technology Environment

- Frontend: React with Vite
- Backend: PHP
- Database: MySQL
- Local hosting: MAMP
- Demo access: Cloudflare tunnel

The preliminary investigation showed that the project is practical, implementable, and suitable for an academic software engineering project.

## 2.3 Feasibility Study

### Technical Feasibility

The project is technically feasible because it uses widely available tools and technologies. React enables efficient frontend development, PHP provides backend support for API handling, and MySQL offers reliable database storage. The project can be developed and executed on a standard student laptop using MAMP.

### Economic Feasibility

The cost of development is low because the project uses open-source or freely available technologies. Existing hardware and internet resources are sufficient for implementation and classroom demonstration. Therefore, the economic feasibility of the project is high.

### Operational Feasibility

The system is operationally feasible because it is easy to use and aligns well with academic workflows. Faculty members can quickly understand quiz creation features, while students can use the platform with minimal training.

### Time Feasibility

The development of the project is manageable within the academic semester timeline. The work can be divided into phases such as analysis, design, development, testing, and documentation.

## 2.4 Project Planning

The project was planned in a phased manner to ensure smooth implementation. The major phases are:

1. Requirement gathering and analysis
2. Selection of tools and technologies
3. Frontend design
4. Backend API development
5. Database design and integration
6. Quiz workflow implementation
7. AI integration for quiz generation
8. Testing and debugging
9. Hosting and access trial
10. Documentation and report preparation

## 2.5 Project Scheduling

The project schedule was organized in a progressive order.

### PERT-Based Task Sequence

Requirement Analysis -> Design -> Backend Development -> Frontend Development -> Database Integration -> Testing -> Hosting Trial -> Documentation

### Gantt-Style Schedule Summary

| Activity | Week 1 | Week 2 | Week 3 | Week 4 | Week 5 | Week 6 |
|---|---|---|---|---|---|---|
| Requirement Analysis | Yes |  |  |  |  |  |
| System Design | Yes | Yes |  |  |  |  |
| Database Design |  | Yes |  |  |  |  |
| Backend Development |  | Yes | Yes |  |  |  |
| Frontend Development |  |  | Yes | Yes |  |  |
| Integration |  |  |  | Yes |  |  |
| Testing |  |  |  | Yes | Yes |  |
| Hosting Trial |  |  |  |  | Yes |  |
| Documentation |  |  |  |  | Yes | Yes |

## 2.6 Software Requirement Specification (SRS)

### Functional Requirements

- The system shall allow student registration.
- The system shall allow student login.
- The system shall allow faculty login.
- The system shall allow faculty to create quizzes manually.
- The system shall allow faculty to generate AI-based quizzes.
- The system shall allow students to attempt available quizzes.
- The system shall save student results.
- The system shall show result history and analytics.

### Non-Functional Requirements

- The system should be easy to use.
- The system should load quickly in normal academic usage.
- The system should support responsive access on phone and laptop.
- The system should provide maintainable modular code structure.

### Hardware Requirements

- Laptop/Desktop
- Minimum 4 GB RAM
- Internet connection for AI generation and public demo access

### Software Requirements

- Node.js and npm
- PHP
- MySQL
- MAMP
- Modern web browser

## 2.7 Software Engineering Paradigm Applied

The project follows an **incremental development paradigm**. Instead of building the entire system at once, it was developed feature by feature. Authentication, quiz management, student flow, analytics, UI improvements, and hosting support were implemented in stages.

This approach made the project easier to test, debug, and improve during development.

## 2.8 Data Models and Diagrams

The following models and diagrams are appropriate for the final report:

- Use Case Diagram
- Entity Relationship Diagram
- Data Flow Diagram
- Activity Diagram
- Sequence Diagram

### Major Entities

- Student
- Faculty
- Quiz
- Question
- Result

### Data Flow Summary

1. User sends request from frontend.
2. Backend receives and validates the request.
3. Database stores or retrieves data.
4. Response is sent back to the frontend.
5. UI displays results to the user.

---

# 3. SYSTEM DESIGN

## 3.1 Modularization Details

The project is divided into modules so that each feature is handled independently and can be maintained easily.

### Authentication Module

- Student registration
- Student login
- Faculty login

### Faculty Module

- Create quiz
- Add questions
- Generate AI quiz
- Edit generated quiz
- View quizzes
- View results and analytics

### Student Module

- View available quizzes
- Start quiz
- Submit quiz
- View scores

### Utility Module

- API helper functions
- Local and session storage handling
- Quiz session management

## 3.2 Data Integrity and Constraints

The system uses IDs and relationships to maintain structured data flow between quizzes, questions, students, and results. Important constraints include:

- Every student should have a unique email address.
- Each question must be associated with a valid quiz.
- Each result must be associated with a valid quiz.
- Required fields must not remain empty during insertion.
- Score values should remain valid according to quiz attempts.

These constraints help preserve consistency and reduce invalid data entry.

## 3.3 Database Design / Procedural Design / Object-Oriented Design

### Database Design

The backend uses MySQL to store records in separate tables for students, faculty, quizzes, questions, and results. This separation improves organization and reduces redundancy.

### Procedural Design

The backend logic is implemented using PHP scripts that process incoming requests, validate inputs, interact with the database, and return JSON responses.

### Frontend Logical Design

The frontend follows component-based design using React, where pages and reusable components are organized separately. Routing is handled through React Router.

## 3.4 User Interface Design

The user interface is designed to be clear, responsive, and easy to navigate.

### Important Screens

- Home page
- Student login page
- Student registration page
- Faculty login page
- Faculty dashboard
- Student dashboard
- Create quiz page
- AI quiz generation page
- Quiz attempt page
- Student score history page
- Faculty analytics page

### Design Considerations

- role-based access separation
- readable forms
- dashboard-style data presentation
- responsive layout for laptop and mobile
- quick access to quiz actions and result summaries

## 3.5 Test Cases

### Unit Test Cases

| Test Case | Input | Expected Result |
|---|---|---|
| Student Registration | Valid student details | Student registered successfully |
| Student Login | Valid credentials | Student dashboard opens |
| Faculty Login | Valid credentials | Faculty dashboard opens |
| Create Quiz | Valid quiz title and duration | Quiz created successfully |
| Add Questions | Valid question data | Questions saved successfully |
| AI Quiz Generation | Valid topic and count | AI quiz created |
| Save Result | Valid quiz result | Result saved in database |

### System Test Cases

| Test Case | Scenario | Expected Result |
|---|---|---|
| Complete Student Flow | Register, login, attempt quiz, submit | Full process completed successfully |
| Complete Faculty Flow | Login, create quiz, review results | Faculty workflow completed successfully |
| Search Quiz | Search available quiz by title | Matching quizzes displayed |
| Analytics View | View dashboard data | Analytics summary displayed correctly |
| Public Demo Access | Open cloud tunnel URL externally | Website accessible on mobile/laptop |

---

# 4. CODING

## 4.1 SQL Commands for Database Creation, Data Insertion and Access Rights

### Create Database

```sql
CREATE DATABASE online_quiz;
USE online_quiz;
```

### Create Students Table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);
```

### Create Faculty Table

```sql
CREATE TABLE faculty (
    faculty_id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL
);
```

### Create Quizzes Table

```sql
CREATE TABLE quizzes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    duration INT NOT NULL,
    total_questions INT DEFAULT 0
);
```

### Create Questions Table

```sql
CREATE TABLE questions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    quiz_id INT NOT NULL,
    question TEXT NOT NULL,
    option_a VARCHAR(255) NOT NULL,
    option_b VARCHAR(255) NOT NULL,
    option_c VARCHAR(255) NOT NULL,
    option_d VARCHAR(255) NOT NULL,
    correct_answer CHAR(1) NOT NULL,
    FOREIGN KEY (quiz_id) REFERENCES quizzes(id)
);
```

### Create Results Table

```sql
CREATE TABLE results (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student VARCHAR(100) NOT NULL,
    quiz_id INT NOT NULL,
    quiz_title VARCHAR(255) NOT NULL,
    score INT NOT NULL,
    submitted_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (quiz_id) REFERENCES quizzes(id)
);
```

### Sample Insert Command

```sql
INSERT INTO faculty (faculty_id, name, password)
VALUES ('FAC-1001', 'Faculty User', 'password123');
```

## 4.2 Complete Project Coding

The project is implemented using separate frontend and backend modules.

### Frontend Files

- `App.jsx`
- `StudentDashboard.jsx`
- `FacultyDashboard.jsx`
- `TakeQuiz.jsx`
- `AIQuiz.jsx`
- `CreateQuiz.jsx`
- `MyScores.jsx`
- `api.js`

### Backend Files

- `register.php`
- `student_login.php`
- `faculty_login.php`
- `create_quiz.php`
- `create_question.php`
- `generate_ai_quiz.php`
- `save_result.php`
- `get_student_results.php`
- `get_all_results.php`

## 4.3 Comments and Description of Coding Segments

The coding of the project is organized according to functional modules. The frontend pages are responsible for data collection, user interaction, and display. Backend scripts process requests, perform validation, connect to the database, and return structured responses.

The utility files reduce repetition by handling common tasks such as API path generation, storage access, and quiz session management. This improves maintainability and code clarity.

---

# 5. STANDARDIZATION OF CODING

## 5.1 Code Efficiency and Error Handling

The project aims to maintain code efficiency by separating reusable logic into common utility functions and by handling tasks in modular form. Error handling is performed at both frontend and backend levels. The frontend displays alerts or fallback states, while the backend returns structured error messages in JSON format.

## 5.2 Parameters Calling / Passing

Parameters are passed between frontend and backend using JSON request bodies and query strings. React components pass data using props and controlled state updates. PHP backend scripts accept request input, validate values, and return output in JSON format.

## 5.3 Validation Checks

Validation checks are applied throughout the application, such as:

- required field validation in forms,
- quiz creation validation,
- login credential validation,
- question field validation,
- score/result request validation,
- conditional checks before saving records.

---

# 6. TESTING

## 6.1 Testing Techniques and Testing Strategies Used

The project was tested using manual functional testing, integration testing, interface testing, and complete end-to-end flow verification. Each module was tested individually before integration with the complete system.

## 6.2 Testing Plan Used

The testing plan was carried out in the following sequence:

1. Authentication testing
2. Quiz creation testing
3. Student quiz attempt testing
4. Result storage testing
5. Analytics testing
6. Hosting and external access trial

## 6.3 Test Reports for Unit Test Cases and System Test Cases

The major test results indicated that:

- student registration and login worked correctly,
- faculty login worked correctly,
- manual quiz creation worked correctly,
- AI-based quiz generation worked correctly,
- quiz attempt and result storage worked correctly,
- score history and faculty analytics were displayed successfully,
- temporary hosting through Cloudflare tunnel worked for public access.

## 6.4 Debugging and Code Improvement

During development, several issues were identified and corrected, including:

- restoring required runtime dependencies,
- adjusting Vite public host handling for Cloudflare tunnel use,
- improving theme consistency,
- verifying build success after UI changes,
- checking public mobile accessibility for the class demo.

---

# 7. SYSTEM SECURITY MEASURES

## 7.1 Database / Data Security

The project uses structured database storage and role separation for student and faculty workflows. Data is stored in dedicated tables to maintain organization. Basic validation checks are applied before saving or fetching data.

## 7.2 Creation of User Profiles and Access Rights

The system distinguishes between student and faculty users. Students can register, log in, attempt quizzes, and view their own scores. Faculty can log in, create quizzes, generate questions, and review result analytics.

For a more secure production environment, stronger authentication and authorization methods can be implemented in future versions.

---

# 8. COST ESTIMATION OF THE PROJECT

## 8.1 Estimated Cost

| Resource | Estimated Cost |
|---|---|
| Development software | Minimal / Open source |
| Local machine | Existing hardware |
| MAMP setup | Existing local setup |
| Internet usage | Minimal |
| Temporary public demo setup | Minimal |

## 8.2 Cost Estimation Model

The project follows a low-cost prototype model. Since open-source tools and existing hardware are used, the total development cost remains low. The major investment lies in time, effort, and testing rather than software licensing.

---

# 9. REPORTS

The system provides the following report-oriented outputs:

- student score history,
- faculty all-result view,
- faculty quiz-wise results,
- average score and attempts summary,
- dashboard-based performance indicators.

In the final report, sample screenshots of these report screens should be inserted in proper order with figure numbers and captions.

---

# 10. FUTURE SCOPE AND FURTHER ENHANCEMENT

The future scope of the project includes:

- stronger authentication and authorization,
- server-side score validation,
- improved result export in PDF or Excel format,
- email-based notifications,
- better reporting and leaderboard features,
- permanent public hosting support,
- question bank management,
- negative marking and advanced quiz patterns,
- institution-level admin control panel.

---

# 11. BIBLIOGRAPHY

1. React Official Documentation  
2. Vite Official Documentation  
3. PHP Official Documentation  
4. MySQL Official Documentation  
5. Tailwind CSS Documentation  
6. face-api.js Documentation  
7. Cloudflare Tunnel Documentation  
8. Software Engineering reference material and classroom notes

---

# 12. APPENDICES

## Appendix A: Suggested Screenshots

- Home page
- Student login
- Student dashboard
- Faculty dashboard
- Create quiz page
- AI quiz generation page
- Quiz attempt page
- My scores page
- Faculty analytics page
- Public hosting screenshot

## Appendix B: Suggested Diagrams

- Use Case Diagram
- ER Diagram
- DFD
- Activity Diagram
- Sequence Diagram

## Appendix C: Deployment Summary

- Local backend served using MAMP
- Frontend served using Vite
- Temporary public hosting enabled using Cloudflare tunnel

---

# 13. GLOSSARY

- **API**: Application Programming Interface  
- **UI**: User Interface  
- **SRS**: Software Requirement Specification  
- **PERT**: Program Evaluation Review Technique  
- **DFD**: Data Flow Diagram  
- **ER Diagram**: Entity Relationship Diagram  
- **DBMS**: Database Management System  
- **AI**: Artificial Intelligence  

---

# FINAL EDITING NOTES

Before copying this into Word, replace:

- `[STUDENT NAME]`
- `[ENROLLMENT NUMBER]`
- `[FACULTY MENTOR NAME]`
- `[DESIGNATION]`

Then:

- apply Word heading styles,
- insert page numbers,
- add screenshots,
- add diagrams,
- adjust spacing to match the sample format shared by your mentor.
