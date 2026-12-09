# DevPlan - Requirements Specification

## 1. Introduction

**Version:** 0.1  
**Status:** Draft

### 1.1 Project Description
DevPlan is a project management application designed for individual software developers. It enables users to 
manage multiple projects, while maintaining an overview on tasks, deadlines and progress of all projects. 

Additionally, DevPlan allows users to manually link specific code references, such as code segments, files, branches, or
commits, to their corresponding development tasks. This creates a direct connection between project management and software 
development, making it easier to locate relevant code and understand the implementation context of individual tasks.

### 1.2 Project Goals
The main goals of DevPlan are to improve the efficiency and organization of the software development process.

The application aims to:
- Provide faster access to relevant code by linking code references to development tasks.
- Improve project organization and task management.
- Provide a clear overview of development progress across multiple projects.
- Simplify the management of deadlines and milestones.
- Improve the overall development experience throughout all phases of a project.

### 1.3 Target Audience

DevPlan initially targets individual software developers, including students, freelancers, and hobby developers who want 
to organize and manage their software projects more efficiently.
In future versions, the application may be extended to support collaborative project management, allowing smaller 
development teams to use DevPlan together.

## 2. Project Scope

### 2.1 Included Features

The initial version of DevPlan (Version 1.0) will focus on providing the core functionality required to organize and 
manage individual software development projects.

The included features are:

- **Project Management:** Create, edit, view, delete, and archive software projects.
- **Task Management:** Create, edit, delete, and organize tasks within projects. Tasks can include descriptions, priorities, deadlines, and statuses.
- **Kanban Board:** Display tasks in different status columns and allow users to move tasks between them.
- **Milestone Management:** Create milestones with descriptions and deadlines to structure project progress.
- **Progress Tracking:** Provide an overview of project progress based on completed and outstanding tasks.
- **Notes:** Create and manage notes associated with individual projects and tasks.
- **Code References:** Manually store links or references to relevant code locations and associate them with development tasks.

### 2.2 Excluded Features

The following features are explicitly excluded from the initial version of DevPlan:

- **Multi-User Support:** Version 1.0 is designed for individual users and does not support shared accounts or collaborative project management.
- **GitHub Integration:** No automatic synchronization with GitHub or other version control platforms.
- **Code Editor:** DevPlan will not include an integrated code editor or code viewer.
- **Code Analysis:** No automatic detection, analysis, or mapping of code segments to development tasks.
- **Team Management:** Features such as user roles, permissions, and team collaboration are not part of Version 1.0.
- **Mobile Application:** The initial version will be developed as a desktop application. Dedicated mobile applications are not included in Version 1.0.

## 3. Functional Requirements

### 3.1 Project Management

In Version 1.0 of DevPlan you will be able to create, edit, archive and delete projects. Every project will have 
a name, tasks, deadlines, descriptions, milestones and progress information.

### 3.2 Task Management

Tasks in DevPlan will have a description, optional notes, a priority, an optional deadline, an integer weight point value, and optional code references.
Each task must have a positive integer weight point value. Weight points of completed tasks will contribute to the overall project progress.
Users can move tasks between the different columns of the Kanban board to update their status.

### 3.3 Kanban Board

The Kanban board will display tasks in 3 different states:
- **Backlog:** Tasks that have not been started yet.
- **In Progress:** Tasks that are currently being worked on.
- **Done:** Tasks that have been completed.

Users can move tasks between columns to update their status.

Future versions may introduce additional states or customizable Kanban boards, particularly to support the needs of development teams.

### 3.4 Milestone Management

Users can create and manage milestones within each project. Each milestone has a name, description, and deadline. 
Milestones can be associated with one or more tasks that define their completion criteria.
A milestone is considered completed once all associated tasks have been completed.

### 3.5 Progress Tracking

DevPlan provides an overview of the development progress of each project.

Progress is displayed using the following metrics:

- Number of completed tasks compared to the total number of tasks.
- Earned weight points compared to the total available weight points.
- Overall project completion percentage based on task weight points.

### 3.6 Notes

Each project and task provides a dedicated section for notes. Users can create, edit, and delete notes containing additional 
information, remarks, or important details.

### 3.7 Code References

Users can manually add URLs to individual tasks, linking to relevant locations in the codebase.
These references allow users to quickly access the corresponding code locations, for example, through GitHub links to files, branches, or commits.

## 4. Non-Functional Requirements

### A. Platform Compatibility

- NFR-001	DevPlan shall be provided as a standalone desktop application.
- NFR-002	DevPlan v1.0 shall support Windows.
- NFR-003	The application architecture shall allow future support for Linux and macOS.

### B. Offline Availability

- NFR-004	DevPlan shall be fully usable without an active internet connection.
- NFR-005	All application data shall be stored locally on the user's device.
- NFR-006	All persisted data shall remain available after restarting the application.

### C. Data Integrity and Reliability

- NFR-007	The application shall ensure data consistency when creating, updating or deleting records.
- NFR-008	Database transactions shall prevent partially completed operations from leaving inconsistent data.
- NFR-009	The application shall provide a mechanism to create and restore local database backups.

### D. Usability

- NFR-010	The user interface shall be intuitive and consistent.
- NFR-011	Common operations shall require as few interaction steps as reasonably possible.
- NFR-012	The application shall provide clear feedback when an operation succeeds or fails.

### E. Performance

- NFR-013	The application shall respond to common user interactions without noticeable delays under normal operating conditions.
- NFR-014	The application shall support managing multiple projects with a large number of associated tasks without significant performance degradation.

### F. Maintainability

- NFR-015	The application shall use a modular architecture that separates presentation, business logic and data persistence.
- NFR-016	The source code shall follow consistent naming conventions and coding standards.
- NFR-017	Core business logic shall be covered by automated tests.

### G. Usage Constraints

- NFR-018 The application shall start without requiring user authentication.
- NFR-019 The application shall operate as a single-user application on the local device.

### H. Security

- NFR-020 Access to application data shall be restricted to the operating system user account under which DevPlan is running.

## 5. Technical Constraints

### A. Programming Languages

- TC-001 The backend shall be implemented using Java 21.
- TC-002 The frontend shall be implemented using TypeScript.
- TC-003 HTML and CSS shall be used for the structure and styling of the frontend.
- TC-004 Rust shall be used for the native desktop integration provided by Tauri.

### B. Frontend Technologies

- TC-005 React shall be used as the frontend framework.
- TC-006 Tailwind CSS shall be used for frontend styling.
- TC-007 React Router shall be used for frontend navigation.

### C. Backend Technologies

- TC-008 Spring Boot shall be used as the backend framework.
- TC-009 Spring Web shall be used to implement the REST API.
- TC-010 Spring Data JPA and Hibernate shall be used for database access and object-relational mapping.
- TC-011 Flyway shall be used to manage database schema migrations.
- TC-012 JUnit 5 shall be used for automated backend testing.
- TC-013 Mockito shall be used for mocking dependencies during tests.

### D. Database Technologies

- TC-014 SQLite shall be used as the local relational database.
- TC-015 The application shall not require a separate database server.
- TC-016 Database access shall be handled by the Spring Boot backend.

### E. Desktop Framework

- TC-017 Tauri 2 shall be used to package DevPlan as a standalone desktop application.
- TC-018 The React frontend shall be integrated into the Tauri desktop environment.
- TC-019 The application shall initially be built and distributed for Windows.

### F. Development Tools

- TC-020 Git shall be used for version control.
- TC-021 GitHub shall be used to host the project's remote repository.
- TC-022 IntelliJ IDEA shall be used as the primary development environment.

### G. Deployment and Runtime Environment

- TC-023 The application shall be distributed as an installable desktop application.
- TC-024 The frontend and backend shall be bundled with the desktop application.
- TC-025 The backend shall run locally on the user's device.
- TC-026 The application shall not require an active internet connection during normal operation.^^