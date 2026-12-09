# DevPlan – Functional Requirements

**Version:** 0.1  
**Status:** Draft

## 1. Project Management

### FR-001 – Create Project
The system must allow users to create a new project by providing a project name and description. A project may also have an optional deadline.

### FR-002 – View Projects
The system must allow users to view all existing projects in a centralized project overview.

### FR-003 – View Project Details
The system must allow users to view the details of an individual project, including its tasks, milestones, deadlines, and progress.

### FR-004 – Edit Project
The system must allow users to edit the name, description, and deadline of existing projects.

### FR-005 – Archive Project
The system must allow users to archive projects. Archived projects must no longer appear in the active project overview but remain stored in the system.

### FR-006 – Delete Project
The system must allow users to permanently delete projects.

### FR-049 – Restore Project
The system must allow users to restore archived projects, making them visible in the active project overview again while preserving their associated data.

### FR-052 – Delete Project Dependencies
When a project is permanently deleted, all associated tasks, milestones, project notes, task notes, and code references must also be deleted.

## 2. Task Management

### FR-007 – Create Task
The system must allow users to create tasks associated with a specific project.

### FR-008 – View Tasks
The system must allow users to view all tasks associated with a project.

### FR-009 – View Task Details
The system must allow users to view the details of an individual task, including its description, priority, deadline, weight points, notes, status, and code references.

### FR-010 – Edit Task
The system must allow users to edit the properties of existing tasks.

### FR-011 – Delete Task
The system must allow users to delete existing tasks.

### FR-012 – Task Description
Each task must have a description.

### FR-013 – Task Priority
Each task must have a priority indicating its importance.

### FR-014 – Task Deadline
Each task may have an optional deadline.

### FR-015 – Task Weight Points
Each task must have a positive integer weight point value representing its contribution to the overall project progress.

### FR-016 – Task Status
Each task must have a status indicating its current state of completion.

### FR-017 – Task Notes
Each task may contain notes. Users must be able to create, edit, and delete notes associated with individual tasks.

### FR-018 – Task Code References
Each task may contain one or more code references linking to relevant locations in the codebase.

### FR-051 – Task Project Association
Each task must be associated with exactly one project.

### FR-054 – Task Priority Levels
Each task must have exactly one of four priority levels: Low, Medium, High, or Critical.

## 3. Kanban Board

### FR-019 – Task Status Columns
The Kanban board must display tasks in three separate columns: Backlog, In Progress, and Done.

### FR-020 – Task Status Assignment
Each task must be assigned to exactly one of the following statuses: Backlog, In Progress, or Done.

### FR-021 – Move Tasks
The system must allow users to move tasks between the three Kanban columns.

### FR-022 – Update Task Status
Whenever a task is moved to another Kanban column, its status must be updated accordingly and permanently stored.

### FR-023 – Display Tasks by Status
The Kanban board must display each task in the column corresponding to its current status.

## 4. Milestone Management

### FR-024 – Create Milestone
The system must allow users to create milestones associated with a specific project. Users must assign at least one existing task from the same project to a milestone during its creation.

### FR-025 – View Milestones
The system must allow users to view all milestones associated with a project.

### FR-026 – Edit Milestone
The system must allow users to edit existing milestones.

### FR-027 – Delete Milestone
The system must allow users to delete existing milestones.

### FR-028 – Milestone Information
Each milestone must have a name and description. A milestone may also have an optional deadline.

### FR-029 – Assign Tasks to Milestones
The system must allow users to associate additional tasks with existing milestones, provided that the tasks belong to the same project as the milestone.

### FR-030 – Milestone Completion
A milestone must be considered completed once all tasks associated with it have reached the Done status.

### FR-031 – Milestone Progress
The system must display the completion status of each milestone based on its associated tasks.

### FR-047 – Delete Empty Milestones
The system must automatically delete a milestone if it no longer has any associated tasks, regardless of whether the last task was deleted or manually disassociated.

### FR-050 – Update Milestone Completion
The system must automatically update the completion status of a milestone whenever the status of an associated task changes.

### FR-053 – Multiple Milestone Associations
The system must allow a task to be associated with multiple milestones within the same project.

### FR-055 – Remove Task from Milestone
The system must allow users to remove task associations from existing milestones. If the last associated task is removed, the milestone must be automatically deleted.

## 5. Progress Tracking

### FR-032 – Project Task Progress
The system must display the number of completed tasks compared to the total number of tasks within a project.

### FR-033 – Earned Weight Points
The system must calculate and display the total weight points earned from completed tasks.

### FR-034 – Total Weight Points
The system must calculate and display the total available weight points of all tasks within a project.

### FR-035 – Project Completion Percentage
The system must calculate and display the overall project completion percentage based on earned weight points compared to total available weight points.

### FR-036 – Empty Project Progress
The system must display a project progress of 0% if the project does not contain any tasks.

### FR-048 – Recalculate Project Progress
The system must automatically recalculate the overall project progress whenever a task is created, deleted, or its weight point value or completion status changes.

## 6. Notes

### FR-037 – Create Project Notes
The system must allow users to create notes associated with individual projects.

### FR-038 – Edit Project Notes
The system must allow users to edit existing project notes.

### FR-039 – Delete Project Notes
The system must allow users to delete project notes.

### FR-040 – Create Task Notes
The system must allow users to create notes associated with individual tasks.

### FR-041 – Edit Task Notes
The system must allow users to edit existing task notes.

### FR-042 – Delete Task Notes
The system must allow users to delete task notes.

## 7. Code References

### FR-043 – Add Code Reference
The system must allow users to add code references to individual tasks by providing a URL.

### FR-044 – View Code References
The system must display all code references associated with a task.

### FR-045 – Remove Code Reference
The system must allow users to remove existing code references from a task.

### FR-046 – Open Code Reference
The system must allow users to open a stored code reference through its associated URL.