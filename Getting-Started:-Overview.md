Welcome to the GroupPilot Wiki!

## ITR3 Features
- Student can submit their weekly team health check-in survey
- Student can view their past weekly health check-in history
- Professor can publish weekly surveys for courses
- Professor can view weekly health summary and missing submissions per course
- Visual health indicators (green/yellow/red) on student check-in history
- Student can submit team availability and time slot preferences
- Professor can view team availability and overlapping time slots for scheduling
- Student can submit group formation survey with skills, interests and preferences
- AI-powered automatic group sorting based on survey responses
- Professor can view formed groups and move students between groups
- Student can view their assigned group and team members
- Bug fixes and code quality improvements
- Expanded unit test coverage across service and repository layers

## ITR2 Features
- Group Formation based on skill
- Group Formation based on topic
- Form survey quiz for group formation
- stored answers from quiz for formation

## ITR1 Features
- Login/ Registration system
- Repository stored account credentials, and questions
- Role Specific Accounts; Specified at time of account registration where the user is promtped to select if they're a student or professor


## Project Overview Rewrite
StudyPilot/Group pilot is a web-based academic tool designed to support instructors by creating group formations. The system will automatically generate groups based on a survey, written by the administrator or automatically generated from uploaded instructional content. StudyPilot can create student groups, either randomly or based on survey responses, to facilitate collaboration and group work. The platform streamlines both course content management and student interaction, making academic workflows more efficient for instructors.

## Project Overview

StudyPilot is a web-based academic workflow tool designed to support instructors by reducing repetitive administrative tasks. The system automatically generates course materials such as quizzes, assignments, surveys, and study guides from uploaded instructional content. It also manages student inquiries, reusing instructor-approved responses to ensure consistency.

Additionally, StudyPilot can create student groups, either randomly or based on survey responses, to facilitate collaboration and group work. The platform streamlines both course content management and student interaction, making academic workflows more efficient for instructors.


## System Architecture Organization
StudyPilot uses a **layered architecture** to separate responsibilities and keep the system organized, maintainable, and easy to extend in later iterations.

Each layer performs a specific role and only interacts with the layer directly below it.

---

### Layer Structure

```

GUILayer → BusinessLogicLayer → DataAccessLayer → DomainModel

```

---

### Domain Model
**Location:** `DomainModel/`

Defines the core system data structures.

Example:
- `User.java`

This layer represents what the system is (users, data objects) and contains no UI or database logic.

---

### Data Access Layer
**Location:** `DataAccessLayer/`

Handles how data is stored and retrieved.

Example:
- `UserRepo.java`

In ITR1 this acts as a stub database, storing data in memory instead of using PostgreSQL(which was what was used for development)

---

### Business Logic Layer
**Location:** `BusinessLogicLayer/`

Contains the application’s rules and processing.

Example:
- `Authentication.java`

This layer controls how login and other operations work, using the repository for data access.

---

### GUI Layer
**Location:** `GUILayer/`

Manages user interaction and application flow.

Examples:
- `AuthenticationController.java`
- `LandingController.java`

This layer receives input and calls the business logic, but does not handle data storage directly.

---

### Dependency Flow

Dependencies move in one direction only:

GUI depends on Business Logic
Business Logic depends on Data Access
Data Access depends on Domain Model

This prevents tight cohesion between components and allows them to be replaced later without affecting the rest of the system.

---


This structure allows the system to grow while remaining easy to maintain and modify.

