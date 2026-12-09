# DevPlan - Requirements Specification

## 1. Introduction

**Version:** 0.1  
**Status:** Draft

### 1.1 Project Description
DevPlan is a web-based project management application designed for individual software developers. It enables users to 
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
- **Mobile Application:** The initial version will be developed as a web application without a dedicated mobile application.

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

## 5. Technical Constraints