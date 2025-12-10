

The Task Tracker page allows users to manage project stories and tasks within a sprint. Users can create, edit, assign, and track tasks across different stages (To Do, In Progress, Done). The Task Tracker integrates with GitHub to sync issues directly into the board.

## Accessing the Task Tracker

From the Dashboard, click the **Task Tracker** link or icon. This opens the Task Tracker page for the current week.

## Task Tracker Page Overview

The page is divided into three main sections:

### 1. Story List

* Displays all story points for the current week.
* Each story represents a group of tasks.
* The active story’s tasks are shown in the task board.
* Users can:

  * Click a story to view its tasks.
  * Double-click a story name to rename it.
  * Add a new story point using the **+ New Story Point** button.

### 2. Task Board

* Contains three columns:

  * **To Do** – tasks not yet started.
  * **In Progress** – tasks being worked on.
  * **Done** – completed tasks.
* Tasks are displayed as cards with:

  * Title
  * Badge (priority/label)
  * Due date
  * Assignee (selectable from team members)
* Users can:

  * Add new tasks using **+ New Task** buttons.
  * Drag and drop tasks between columns.
  * Edit task fields directly on the card.
  * Assign tasks to team members.
  * Completed tasks automatically update their due date to “Completed” when moved to the Done column.

## Editing and Managing Tasks

* **Add Task** – Click the **+ New Task** button in a column to create a new task.
* **Edit Task** – Click on a task title, badge, or due date to edit. Changes auto-save on blur.
* **Assign Task** – Select a team member from the assignee dropdown. Tasks assigned to a member are displayed in bold.
* **Drag & Drop** – Move tasks between columns to update their status.

## Story Management

* **Add Story** – Click **+ New Story Point** to create a new story.
* **Rename Story** – Double-click a story name to rename it. Changes propagate to stored data.
* **Activate Story** – Click a story to view its tasks in the task board.

## Saving and Loading

* All tasks and stories are saved to the backend via API.
* Tasks automatically save on edits, reordering, or assignment changes.
* Tasks and stories are loaded on page load from the API.

## Back to Dashboard

* The **Back to Dashboard** button redirects users based on their role:

  * Professor → Professor Dashboard
  * Teaching Assistant → TA Dashboard
  * Student → Student Dashboard
  * Team Lead → Team Lead Dashboard

## Key Features

* Organize tasks by story points and progress columns.
* Add, edit, assign, and complete tasks.
* Drag-and-drop interface for task status updates.
* Auto-saving of task and story changes.
* Role-based dashboard navigation.
