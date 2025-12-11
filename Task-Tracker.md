# Task Tracker
## Team Task Tracker Documentation

The Task Tracker page allows users to manage project stories and tasks within a sprint-style board. Users can organize work across three stages (To Do, In Progress, Done) and integrate the board with GitHub for synchronization and updates.

The following is a list of all features:

---

### 1. Accessing the Task Tracker

From the Dashboard, click the **Task Tracker** link or icon.  
This opens the Task Tracker page for the current week.

---

### 2. Page Layout Overview

The Task Tracker page includes the following major sections:

- Page Header & Navigation  
- GitHub Integration Controls  
- Story List  
- Task Board (To Do, In Progress, Done Columns)  

Each section is detailed below.

---

### 3. Page Header & Navigation

Located at the top of the page.

**Components:**

- **Back to Dashboard Button:**  
  Navigates users back to their respective dashboard based on role.

- **Profile Icon:**  
  Displays a dropdown with:
  - Profile – Opens the user profile page  
  - Log Out – Clears local storage and redirects to the login page  

This header provides quick access to navigation and account controls.

---

### 4. GitHub Integration Controls

Located directly under the page header.

**Buttons Available:**

- **GitHub Config:**  
  Opens the GitHub Repository Configuration modal.

- **Sync GitHub:**  
  Used to import and sync tasks from GitHub into the Task Tracker.

- **Update (🔄 Update):**  
  Pushes task updates from the Task Tracker back to GitHub.

These controls enable two-way communication between the Task Tracker and GitHub.

---

### 7. Issue List

Located on the left side of the board. It displayes all issues that are recorded in github.

**Features:**

- Displays all issues.



Each issue represents an issue reported on github and it can be assigned to any of the team members.

---

### 8. Task Board

Located to the right of the story list.

The task board contains **three task columns**:

- **To Do** – Tasks not started  
- **In Progress** – Tasks currently being worked on  
- **Done** – Completed tasks  

Each column includes:

- A title label  
- A list of tasks  
- A **+ New Task** button  

---

### 9. Task Creation & Management

**Task Actions:**

- **Add Task:** Use **+ New Task** in any column.
- **Edit Task:** Update fields such as title, labels, due date (logic handled via script).  
- **Move Tasks:** Tasks can transition between columns (script behavior).  
- **Assignee:** Assign to specific member  

---

### 10. GitHub Repository Configuration Modal

Opened via the **GitHub Config** button.

**Configuration Options:**

#### A. Personal Access Token
Required for GitHub access (must include `repo` and `read:project`).

#### B. Option 1: GitHub Organization Project
- Organization Name  
- Project Number  

#### C. Option 2: Direct Project ID
- GitHub Project ID  

#### D. Option 3: Repository Issues (Fallback)
- Repository Owner  
- Repository Name  

**Modal Buttons:**

- **Cancel** – Close modal  
- **Test Connection** – Validate GitHub credentials  
- **Save** – Store configuration  

A status message appears after connection checks.

---

### 11. Profile Controls

Located in the top-right corner.

**Dropdown Options:**

- **Profile** – Opens the user’s profile page  
- **Log Out** – Clears stored session data and redirects to login  

---

### 12. Back to Dashboard Navigation

The **Back to Dashboard** button redirects based on stored user role:

- Professor → Professor Dashboard  
- Teaching Assistant → TA Dashboard  
- Student → Student Dashboard  
- Team Lead → Team Lead Dashboard  

---

### 13. Key Features Summary

- Issue-based task grouping  
- Three-column task workflow  
- GitHub integration with:
  - Config  
  - Sync  
  - Update  
- Role-based dashboard navigation  
- Profile and logout controls  