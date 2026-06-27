# A Project Report

## On

**"Online Quiz System with AI-Assisted Quiz Generation"**

## by

**[Student Name]**  
**[Enrollment No.]**

## under the mentorship of

**[Faculty Mentor Name]**  
**[Designation, School of Engineering]**










**MARCH 2026**

**P P SAVANI SCHOOL OF ENGINEERING**  
**P P SAVANI UNIVERSITY**  
**NH NO.: 8, VILLAGE: DHAMDOD, TA. MANGROL, NEAR KOSAMBA, SURAT - 394 125, GUJARAT**

---

# CERTIFICATE

This is to certify that the Project Report submitted by **[Student Name] ([Enrollment No.])** to **P P Savani University** for the partial fulfilment of the subject credit requirements is a bonafide work carried out by the student.

This is to further certify that I have been supervising the Major/Minor Project of **[Student Name] ([Enrollment No.])**.

The contents of this report, in full or in parts, have not been submitted to any other Institute or University for the award of any degree, diploma, or title.

**Sign of Faculty Mentor:** __________________________

**Name of Faculty Mentor:** __________________________

**Date:** __________________________

---

# ACKNOWLEDGEMENT

I express my sincere gratitude to my faculty mentor **[Faculty Mentor Name]**, **[Designation]**, School of Engineering, for constant guidance, motivation, and support throughout the development of this project report and the implementation of the project titled **"Online Quiz System with AI-Assisted Quiz Generation."**

Their valuable suggestions, technical guidance, and continuous encouragement helped me understand the project requirements in depth and complete the work in a structured and effective manner.

I am also thankful to the faculty members of the department for their support and for providing an environment that encouraged learning and practical implementation. I express my gratitude to the Dean, School of Engineering, for providing the opportunity to undertake this project as a part of the academic curriculum.

I would also like to thank my friends and classmates for their help, feedback, and support during testing and validation of the system.

**Name of Student:** [Student Name]  
**Enrollment No.:** [Enrollment No.]

---

# ABSTRACT

The Online Quiz System with AI-Assisted Quiz Generation is a web-based application developed to simplify the process of creating, conducting, and evaluating quizzes for academic use. The system provides separate interfaces for faculty members and students. Faculty users can create quizzes manually, generate quizzes using AI assistance, review question banks, and monitor student performance through analytical dashboards. Students can register, log in, attempt quizzes, and review their scores and performance history.

The project is developed using a modern web stack consisting of a React-based frontend, PHP-based backend APIs, and a MySQL database. The frontend offers an interactive user experience with dashboards, quiz screens, score tracking, and responsive layouts, while the backend handles authentication, quiz management, data storage, result processing, and analytics retrieval. The system also includes camera-based monitoring and browser activity restrictions during quiz attempts to support controlled test-taking.

The main objective of this project is to provide a centralized, digital, and efficient assessment platform that reduces manual effort, speeds up quiz creation and evaluation, and improves accessibility for both teachers and students. The AI-assisted quiz generation feature further enhances the usability of the system by helping faculty produce question sets quickly for classroom and trial examination use.

This project demonstrates the practical application of software engineering principles such as requirement analysis, feasibility study, modular design, database design, interface design, testing, and deployment support in a real-world education-oriented problem domain.

---

# CONTENTS

1. Table of Contents / Index with page numbering  
2. Introduction / Objectives  
3. System Analysis  
   a. Identification of Need  
   b. Preliminary Investigation  
   c. Feasibility Study  
   d. Project Planning  
   e. Project Scheduling (PERT Chart and Gantt Chart)  
   f. Software Requirement Specification (SRS)  
   g. Software Engineering Paradigm Applied  
   h. Data Models / DFD / Control Flow / State / Sequence / ER / Use Case / Activity Diagram  
4. System Design  
   a. Modularization details  
   b. Data integrity and constraints  
   c. Database design / Procedural Design / Object Oriented Design  
   d. User Interface Design  
   e. Test Cases (Unit Test Cases and System Test Cases)  
5. Coding  
   a. SQL commands for database creation, data insertion and access rights  
   b. Complete Project Coding  
   c. Comments and description of coding segments  
6. Standardization of Coding  
   a. Code efficiency / Error handling  
   b. Parameters calling / passing  
   c. Validation checks  
7. Testing  
   a. Testing techniques and testing strategies used  
   b. Testing Plan used  
   c. Test reports for Unit Test Cases and System Test Cases  
   d. Debugging and code improvement  
8. System Security Measures  
   a. Database / data security  
   b. Creation of user profiles and access rights  
9. Cost Estimation of the Project along with Cost Estimation Model  
10. Reports (sample layouts should be placed)  
11. Future scope and further enhancement of the project  
12. Bibliography  
13. Appendices (if any)  
14. Glossary

---

# 1. INTRODUCTION

The rapid adoption of digital learning platforms has increased the need for reliable and easy-to-use online assessment systems. Conventional paper-based quizzes require manual preparation, invigilation, evaluation, and report generation, which consume significant time and effort. Educational institutions therefore benefit from web-based systems that can automate quiz creation, student participation, result storage, and performance analysis.

The Online Quiz System developed in this project is designed to meet this need. It allows faculty members to create and manage quizzes, while students can attempt quizzes and view their performance. The system also provides AI-assisted quiz generation, which helps faculty quickly create question sets based on a topic, difficulty level, and question count. This feature reduces the effort required to prepare assessments manually and helps conduct quick classroom trials.

The system is intended for institutional or classroom use and is especially suitable for short tests, internal assessments, and demonstration-based examinations.

---

# 2. OBJECTIVES

The main objectives of the project are:

- To develop a web-based quiz platform for faculty and students.
- To provide secure login and separate dashboards for students and faculty members.
- To allow faculty members to create quizzes manually.
- To provide AI-assisted quiz generation for faster quiz preparation.
- To allow students to attempt quizzes through a simple and responsive interface.
- To calculate and store quiz results automatically.
- To display individual student scores and faculty-side analytics.
- To reduce manual effort in quiz preparation, monitoring, and evaluation.
- To enable short trial hosting and access through local or tunneled deployment.

---

# 3. SYSTEM ANALYSIS

System analysis was performed to understand the needs of the intended users and the functions required for successful operation.

## Existing System

In many classrooms, quizzes are still created and evaluated manually. This creates several limitations:

- Time-consuming quiz preparation
- Manual result calculation
- Delayed feedback to students
- Difficulty in maintaining performance history
- Lack of centralized reporting
- Limited flexibility for quick or remote assessments

## Proposed System

The proposed system overcomes these issues by providing:

- Web-based access for students and faculty
- Automatic result recording
- Centralized quiz management
- AI-assisted generation of quiz questions
- Dashboards and analytics for performance monitoring
- Better accessibility for trial and classroom-based testing

---

# 4. IDENTIFICATION OF NEED

The need for this project arises from the requirement to conduct quizzes quickly, efficiently, and digitally in academic settings. Faculty members often need a system that allows them to:

- create quizzes rapidly,
- assign durations and question counts,
- review student attempts,
- and analyze outcomes without manual compilation.

Students need a platform that allows them to:

- register and log in easily,
- access available quizzes,
- attempt them in a structured interface,
- and view their results.

This project addresses both needs within a single integrated platform.

---

# 5. PRELIMINARY INVESTIGATION

The preliminary investigation involved identifying the actors, requirements, technologies, and expected outputs of the system.

## Actors

- Faculty
- Student

## Inputs

- Student registration details
- Login credentials
- Quiz title, duration, and questions
- AI quiz generation parameters such as topic and difficulty
- Student quiz answers

## Outputs

- Quiz lists
- Quiz attempts
- Student score history
- Faculty quiz-wise results
- Basic analytics dashboard

---

# 6. FEASIBILITY STUDY

## Technical Feasibility

The project is technically feasible because it uses well-known technologies:

- React with Vite for frontend
- PHP for backend APIs
- MySQL for database storage
- Local deployment through MAMP
- Public demo access through Cloudflare tunnel when required

The development tools are lightweight and suitable for student-level implementation.

## Economic Feasibility

The project has low development cost because open-source technologies are used. For academic demonstration, the project can run on an existing laptop with MAMP, so infrastructure costs are minimal.

## Operational Feasibility

The system is easy to use for both faculty and students. The dashboards, forms, and quiz interfaces are simple and require minimal training.

## Schedule Feasibility

The system can be developed in phases such as requirement gathering, UI development, backend implementation, testing, and hosting preparation within the academic project timeline.

---

# 7. PROJECT PLANNING

The project was planned in the following phases:

1. Requirement collection and analysis  
2. Technology selection  
3. UI design and page structure planning  
4. Backend API development  
5. Database integration  
6. Quiz workflow implementation  
7. AI quiz generation integration  
8. Testing and bug fixing  
9. Hosting and access preparation  
10. Documentation and report preparation

---

# 8. PROJECT SCHEDULING

## PERT Style Task Flow

Requirement Analysis -> UI Design -> Database Design -> Backend API Development -> Frontend Integration -> Testing -> Deployment Trial -> Documentation

## Gantt Style Schedule

| Phase | Week 1 | Week 2 | Week 3 | Week 4 | Week 5 | Week 6 |
|---|---|---|---|---|---|---|
| Requirement Analysis | Yes |  |  |  |  |  |
| UI Design | Yes | Yes |  |  |  |  |
| Database Design |  | Yes |  |  |  |  |
| Backend Development |  | Yes | Yes |  |  |  |
| Frontend Development |  |  | Yes | Yes |  |  |
| Integration |  |  |  | Yes |  |  |
| Testing |  |  |  | Yes | Yes |  |
| Deployment Trial |  |  |  |  | Yes |  |
| Report Preparation |  |  |  |  | Yes | Yes |

---

# 9. SOFTWARE REQUIREMENT SPECIFICATION (SRS)

## Functional Requirements

- Student registration
- Student login
- Faculty login
- Create quiz metadata such as title and duration
- Add manual quiz questions
- Generate quiz using AI
- Edit AI-generated questions
- View quiz list
- Start quiz
- Submit quiz and store result
- View student result history
- View faculty analytics and quiz-wise results

## Non-Functional Requirements

- Simple and responsive user interface
- Fast loading for classroom use
- Centralized data storage
- Maintainable modular structure
- Easy local hosting and demonstration

## Hardware Requirements

- Laptop/desktop system
- Minimum 4 GB RAM
- Internet connection for tunnel/public demonstration and AI-based generation

## Software Requirements

- macOS/Windows/Linux
- MAMP or equivalent local server stack
- PHP
- MySQL
- Node.js and npm
- Browser such as Chrome, Edge, or Safari

---

# 10. SOFTWARE ENGINEERING PARADIGM APPLIED

The project follows an incremental development approach. Features were implemented module by module and integrated gradually.

## Incremental Modules

- Authentication module
- Faculty dashboard
- Student dashboard
- Quiz creation module
- Quiz attempt module
- Result and analytics module
- AI-based quiz generation module

This approach made testing easier and allowed improvements in small stages.

---

# 11. SYSTEM MODELS AND DIAGRAMS

## Use Case Overview

### Faculty Use Cases

- Log in
- Create quiz
- Generate AI quiz
- Edit questions
- View quizzes
- View student results
- View analytics

### Student Use Cases

- Register
- Log in
- View available quizzes
- Start quiz
- Submit quiz
- View scores

## Data Flow Description

1. User submits credentials.  
2. Backend validates and returns response.  
3. Faculty creates or generates quiz.  
4. Quiz data is stored in database.  
5. Student fetches available quizzes.  
6. Student attempts quiz and submits result.  
7. Result is stored and displayed in dashboards.

## Entity Relationship Overview

The major entities are:

- Students
- Faculty
- Quizzes
- Questions
- Results

Relationships:

- One quiz has many questions.
- One student can have many results.
- One quiz can have many results.

## Diagrams To Be Added In Final Word Report

As per the mentor guidelines, the final report should include project-specific diagrams. For this project, the following should be added:

- Use Case Diagram for Faculty and Student
- Data Flow Diagram (Context Level, Level 1, and if possible Level 2)
- Entity Relationship Diagram
- Activity Diagram for quiz attempt workflow
- Sequence Diagram for login and quiz submission flow
- Control Flow / State representation for quiz session lifecycle

These diagrams should be properly labeled and explained in relation to the project modules.

---

# 12. SYSTEM DESIGN

The project follows a client-server architecture.

## Frontend

Developed using React and Vite, the frontend handles:

- routing,
- user forms,
- dashboards,
- quiz attempt UI,
- analytics presentation,
- local/session storage handling.

## Backend

Developed using PHP, the backend provides APIs for:

- authentication,
- quiz creation,
- question storage,
- AI generation calls,
- result storage,
- analytics retrieval.

## Database

MySQL is used for storing user data, quizzes, questions, and results.

According to the PPSU guideline emphasis, the design section should clearly explain:

- program structure,
- schema design and normalized tables,
- data integrity and constraints,
- user interface design,
- procedural or object-oriented logic used in the system,
- and the suitability of the selected architecture.

---

# 13. MODULARIZATION DETAILS

The project is divided into the following modules:

## 13.1 Authentication Module

- Student registration
- Student login
- Faculty login

## 13.2 Faculty Module

- Create quiz
- Add questions
- Generate AI quiz
- Edit generated quiz
- View all quizzes
- View student results
- View analytics

## 13.3 Student Module

- Student dashboard
- Start quiz
- Attempt quiz
- View score history

## 13.4 Utility Module

- API helper
- Storage utilities
- Active quiz session management

## 13.5 Monitoring Module

- Camera access during quiz
- Face detection integration
- basic tab-switch and copy restriction handling

---

# 14. DATA INTEGRITY AND CONSTRAINTS

The system maintains data integrity using:

- primary keys for major tables,
- quiz-to-question relationship through `quiz_id`,
- result-to-quiz relationship through `quiz_id`,
- input validation at form level,
- required field checks in backend APIs.

Suggested integrity rules:

- Email should be unique in student records.
- `quiz_id` in questions and results should reference a valid quiz.
- Result entries should not be stored for invalid students or non-existent quizzes.
- Score should stay within valid quiz limits.

The final report should also mention:

- entity integrity,
- key constraints,
- alternate keys where required,
- value/range constraints,
- and referential integrity between tables.

---

# 15. DATABASE DESIGN

## Main Tables

### students

- id
- name
- email
- password

### faculty

- faculty_id
- name
- password

### quizzes

- id
- title
- duration
- total_questions

### questions

- id
- quiz_id
- question
- option_a
- option_b
- option_c
- option_d
- correct_answer

### results

- id
- student
- quiz_id
- quiz_title
- score
- submitted_at

## Normalization Note

The database design is intended to follow normalized structure up to practical requirements of the system. The `students`, `quizzes`, `questions`, and `results` tables are separated by purpose to reduce redundancy and support maintainability. In the final report, you can mention that the schema is organized close to 3NF for the major entities and can be further refined for production use.

---

# 16. USER INTERFACE DESIGN

The UI is designed to be simple, modern, and usable on desktop and mobile devices.

## Main Screens

- Home page
- Student login page
- Student registration page
- Faculty login page
- Student dashboard
- Faculty dashboard
- Quiz creation pages
- AI quiz generation page
- Quiz attempt page
- Student score page
- Faculty results page
- Faculty analytics page

## UI Design Principles

- clean navigation,
- role-based screen separation,
- responsive layouts,
- simple form controls,
- visual dashboards for quick understanding.

## Screen Dumps To Include In Final Report

As clearly highlighted in the guideline screenshots, screen layouts and screen shots should be placed properly in the project report. Recommended screenshots for this project:

- Home page
- Student login page
- Student dashboard
- Faculty dashboard
- Create quiz page
- AI quiz generation page
- Quiz attempt page
- Student score history page
- Faculty analytics page
- Hosted public access screenshot

Each screenshot should have a figure number and short description.

---

# 17. CODING AND IMPLEMENTATION

## Frontend Technologies

- React
- Vite
- React Router
- Tailwind-based styling

## Backend Technologies

- PHP
- MySQL

## Important Frontend Files

- `frontend/src/App.jsx`
- `frontend/src/pages/StudentDashboard.jsx`
- `frontend/src/pages/FacultyDashboard.jsx`
- `frontend/src/pages/TakeQuiz.jsx`
- `frontend/src/pages/AIQuiz.jsx`
- `frontend/src/utils/api.js`

## Important Backend Files

- `backend/register.php`
- `backend/student_login.php`
- `backend/faculty_login.php`
- `backend/create_quiz.php`
- `backend/create_question.php`
- `backend/generate_ai_quiz.php`
- `backend/save_result.php`
- `backend/get_all_results.php`
- `backend/get_student_results.php`

## Coding Discussion Required By Guideline

The project guideline places strong emphasis on describing the coding phase. In the final report, explain:

- how the frontend and backend were integrated,
- how algorithms and logic were translated into program code,
- which modules handle user interactions,
- how data flows from the UI to backend to database,
- how coding conventions were followed,
- and where comments are used to improve readability.

---

# 18. SQL COMMANDS

## 18.1 Database Creation

```sql
CREATE DATABASE online_quiz;
USE online_quiz;
```

## 18.2 Students Table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);
```

## 18.3 Faculty Table

```sql
CREATE TABLE faculty (
    faculty_id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL
);
```

## 18.4 Quizzes Table

```sql
CREATE TABLE quizzes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    duration INT NOT NULL,
    total_questions INT DEFAULT 0
);
```

## 18.5 Questions Table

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

## 18.6 Results Table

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

## 18.7 Sample Insert Commands

```sql
INSERT INTO faculty (faculty_id, name, password)
VALUES ('FAC-1001', 'Faculty User', 'password123');
```

```sql
INSERT INTO quizzes (title, duration, total_questions)
VALUES ('HTML Basics Quiz', 20, 10);
```

## Access Rights Note

If required by faculty mentor, add a short section describing user access rights:

- Faculty can create, update, and review quizzes and results.
- Students can register, log in, attempt quizzes, and view their own scores.
- Database rights in academic demo deployment remain managed by the administrator/root setup in MAMP.

---

# 19. TESTING

Testing was performed at both functional and interface levels.

## 19.1 Unit Test Cases

| Test Case | Input | Expected Result | Status |
|---|---|---|---|
| Student Registration | valid name, email, password | registration success | Pass |
| Student Login | valid credentials | student dashboard opens | Pass |
| Faculty Login | valid faculty credentials | faculty dashboard opens | Pass |
| Create Quiz | valid title and duration | quiz record created | Pass |
| Add Questions | valid set of questions | quiz saved | Pass |
| AI Generate Quiz | valid title, topic, count | AI quiz created | Pass |
| Save Result | valid student, quiz, score | result stored | Pass |

## 19.2 System Test Cases

| Test Case | Scenario | Expected Result | Status |
|---|---|---|---|
| Complete Student Flow | register -> login -> quiz -> submit | score visible in history | Pass |
| Complete Faculty Flow | login -> create quiz -> view results | quiz and result visible | Pass |
| Search Quiz | search by title | filtered quiz list displayed | Pass |
| Analytics View | faculty opens analytics | cards and summaries displayed | Pass |
| Tunnel Hosting Trial | cloudflared public URL | app accessible on mobile data | Pass/To be demonstrated |

## Testing Techniques Used

- Functional testing
- Integration testing
- User interface testing
- Manual validation testing
- End-to-end trial execution

## Testing Plan Used

The testing plan followed a staged approach:

1. Individual form and API validation  
2. Module-level testing for login, quiz creation, and result retrieval  
3. Integration testing for complete faculty and student flows  
4. Hosting and access validation through local network and Cloudflare tunnel  
5. Final trial execution to ensure classroom accessibility

## Debugging and Code Improvement

- frontend routing issues were corrected,
- dependency restoration and build verification were performed,
- public tunnel access was configured for external testing,
- theme consistency improvements were applied.

The guideline also expects the student to mention how bugs were identified and corrected. You may add screenshots of:

- successful build output,
- corrected hosting access,
- frontend pages after testing,
- result storage confirmation.

---

# 20. SECURITY MEASURES

The current implementation includes:

- separate student and faculty views,
- quiz session tracking,
- basic camera monitoring during quiz,
- basic browser activity restrictions.

## Recommended Security Improvements

- password hashing,
- server-side score verification,
- proper session/token authentication,
- hiding correct answers from student-facing APIs,
- improved access control for faculty reports.

These improvements should be considered for production deployment.

## System Security Measures To Mention

As per the guideline, emphasize the following in the report:

- confidentiality of user data,
- integrity of quiz and result records,
- authorization based on user roles,
- database-level protection,
- restricted user access according to role,
- and precautions taken for hosted demo usage.

---

# 21. COST ESTIMATION

## Development Cost Estimate

| Resource | Estimated Cost |
|---|---|
| Software tools | Minimal / Open source |
| Local development setup | Existing laptop and internet |
| MAMP | Student/local use |
| Domain/Hosting (optional) | Low for short-term hosting |
| Cloudflare tunnel trial | No direct cost for demo use |

## Cost Estimation Model

For academic implementation, the project follows a low-cost prototype model, where existing hardware and open-source software minimize development expenditure. The guideline also suggests incorporating project estimation and scheduling concepts, so this section may be expanded using a simple effort-based model or functional decomposition estimate.

---

# 22. REPORTS AND SAMPLE LAYOUTS

The system provides the following output/report views:

- student recent results,
- student full score history,
- faculty all-results dashboard,
- faculty quiz-wise result view,
- faculty analytics cards such as published quizzes, attempts, and average score.

Sample report elements include:

- quiz title,
- student name,
- score,
- submission timestamp,
- average score,
- number of attempts.

Sample screen layouts or report snapshots should be added here in the final Word/PDF document.

---

# 23. FUTURE SCOPE

The project can be enhanced further in the following ways:

- role-based secure authentication using sessions or JWT,
- timer synchronization on backend,
- negative marking and sectional quizzes,
- export of results to PDF/Excel,
- email notifications,
- result ranking and leaderboard,
- improved AI prompt customization,
- question bank categorization,
- deployment on a permanent public host,
- admin panel for full institutional control.

---

# 24. BIBLIOGRAPHY

1. React Documentation  
2. Vite Documentation  
3. PHP Documentation  
4. MySQL Documentation  
5. Tailwind CSS Documentation  
6. face-api.js Documentation  
7. Cloudflare Tunnel Documentation  
8. Software Engineering textbook and classroom notes

---

# 25. APPENDICES

## Appendix A: Project File Structure

```text
online-quiz/
  backend/
    register.php
    student_login.php
    faculty_login.php
    create_quiz.php
    create_question.php
    generate_ai_quiz.php
    save_result.php
    ...
  frontend/
    src/
      components/
      pages/
      utils/
    package.json
    vite.config.js
```

## Appendix B: Deployment Trial Notes

- Local backend served through MAMP on port 8888
- Frontend served through Vite on port 5173
- External access enabled using Cloudflare tunnel for class demonstration

## Appendix C: Items To Attach In Final Submission

- Cover page
- Certificate page
- Acknowledgement
- Abstract
- Table of contents with page numbering
- Diagrams
- SQL screenshots if needed
- UI screenshots
- Test case tables
- Hosting screenshots
- Extra code appendices if the mentor asks for them separately

---

# 26. GLOSSARY

- **API**: Application Programming Interface  
- **UI**: User Interface  
- **SRS**: Software Requirement Specification  
- **PERT**: Program Evaluation Review Technique  
- **DFD**: Data Flow Diagram  
- **ER Model**: Entity Relationship Model  
- **JWT**: JSON Web Token  
- **DBMS**: Database Management System  
- **AI**: Artificial Intelligence  
- **HMR**: Hot Module Replacement

---

# FINAL NOTES FOR SUBMISSION

Before final submission, replace all placeholders below:

- `[Student Name]`
- `[Enrollment No.]`
- `[Faculty Mentor Name]`
- `[Designation, School of Engineering]`

You can also insert:

- screenshots of pages,
- ER diagram,
- use case diagram,
- Gantt chart image,
- testing screenshots,
- hosting screenshot,
- database screenshots.

## Guideline Alignment Notes

From the screenshots you shared, the final report should also respect these practical expectations:

- Report should be project-specific, not generic.
- Theory should only be included as needed for your own project.
- Approximate documentation size may be around 25 to 50 pages excluding coding.
- Proper page numbering, formatting, and report organization should be maintained.
- Proper binding, printing, and arrangement of text and images should be considered before final submission.
