# Class Configuration Page  

## Course Setup & Roster Management (Front-End Documentation)

The **Class Configuration Page** allows professors to upload course rosters and update the course description visible to students.  
All interactions occur through clean, card-based UI panels.

---

### 1. Page Layout Overview

The page contains:

- A **top navigation bar**  
- A **Back to Dashboard** button  
- Two main configuration panels:
  - **Class & Staff Rosters**
  - **Course Description**

---

### 2. Navigation Bar

Displayed at the top of the screen.

**Includes:**
- The Conductor Tool logo  
- A **Back to Dashboard** button  
- A profile icon on the right  

---

### 3. Class & Staff Rosters Panel

This card allows uploading CSV files for students and staff.

**Header:**  
**Class & Staff Rosters**

**Description:**  
Upload student and staff roster files for this course.

**Fields:**

- **Student Roster (CSV)**  
  - Format shown: `email,pid,name[,skills]`  
  - File input: *Choose File*

- **Staff Roster (CSV)**  
  - Format shown: `email,pid,name,role`  
  - File input: *Choose File*

**Button:**  
- **Upload Rosters** — triggers upload action for both student and staff files.

---

### 4. Course Description Panel

This card allows editing the short description for the course.

**Header:**  
**Course Description**

**Description:**  
Enter a short description for this course (shown to students).

**Text Area:**  
- Prefilled example text such as:  
  *"Intro to team-based software engineering with Conductor demo course."*

**Button:**  
- **Save Description** — saves the course description.

---

### 5. Key UI Behaviors

- The page uses centered, card-style panels for clarity.  
- File upload inputs are standard browser file selectors.  
- Buttons are styled consistently with the Conductor visual theme.  
- All actions are user-initiated through visible buttons (no auto-save).  
- The Back to Dashboard button returns the user to the professor dashboard.

---

### 6. Summary of Features

- Upload and manage **student** roster.  
- Upload and manage **staff** roster.  
- Update the **course description** displayed to students.  
- Simple, structured interface to configure course essentials.

