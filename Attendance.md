
## Professor View Documentation

The Attendance page enables instructors to create real-time attendance codes for each class meeting and review all past attendance sessions. When students enter the generated code during the active window, they are automatically marked present.

The following is a list of all features:

---

### 1. Accessing the Attendance Page

From the Professor Dashboard, click the card labeled **“Attendance”**.  
This opens the attendance management interface where instructors can:

- Generate new attendance codes  
- Control the active time window  
- View past attendance sessions  
- Track total student check-ins  

---

### 2. Page Layout Overview

The Attendance page includes the following major sections:

- Page Header & Navigation  
- Generate Attendance Code  
- Current Active Code Display  
- Class Attendance Sessions (History Table)  
- Profile Dropdown & Back to Dashboard Controls  

Each section is detailed below.

---

### 3. Page Header & Navigation

**Components:**

- **Brand Title:** *Conductor App* (top-left)  
- **Back to Dashboard Button:** Returns the user to the appropriate dashboard based on their role (Professor, TA, Team Lead, Student).  
- **Profile Icon:** Displays a dropdown with:
  - Profile  
  - Logout  

This header section ensures quick navigation and account management.

---

### 4. Generate Attendance Code

This section allows professors to create a new attendance session using a customizable duration.

#### Features:

#### A. Duration Input

Instructors can specify how long the generated code should remain active.

- Field: **Active for (minutes)**  
- Default: 10 minutes  
- Range: 1–60 minutes  

#### B. Generate Code Button

Clicking **Generate Code**:

- Creates a new unique 6-character attendance code  
- Activates it immediately  
- Stores the session in memory/local storage  
- Displays the active code on the page  
- Starts the expiration countdown  

#### C. Code Display

Once generated, the following information is shown:

- The **attendance code** (e.g., *AB4D29*)  
- Expiration time (e.g., *Expires at 10:24 AM*)  

This code must be shared with students during class.

---

### 5. Attendance Session Management

All previously created attendance sessions are stored and displayed in the **Class Attendance Sessions** section.

#### Session Table Columns:

| Column        | Description                                              |
|---------------|----------------------------------------------------------|
| Session Time  | The date and time the code was generated                 |
| Code          | The unique attendance code for that session              |
| # Present     | Number of students who entered the correct code          |
| Status        | Indicates if the code is still open or expired           |

#### Behavior:

- Sessions are listed **most recent first**.  
- When no sessions exist, the page displays:  
  *“No attendance sessions yet.”*  
- Session expiration is automatically determined using the duration window defined at generation time.  

This section enables instructors to monitor past attendance and compare participation across class meetings.

---

### 6. Profile Controls

Located in the top-right corner:

#### A. Profile Dropdown

Triggered when hovering over the profile icon.  
Contains:

- **Profile** – Opens the instructor’s profile page  
- **Log Out** – Clears user data and redirects to the login page  

#### B. Back to Dashboard

Redirects based on stored role:

- Professor → `/dashboards/professor.html`  
- Teaching Assistant → `/dashboards/ta.html`  
- Team Lead → `/dashboards/team_lead.html`  
- Default → Student Dashboard  

This logic ensures consistent navigation across different roles.

---

### 7. Internal Logic & User Management (Frontend)

The page uses a local fallback user if no backend session is detected.  
The professor view is enforced by:

- Checking saved `currentUser` in `localStorage`  
- Ensuring the user role is *professor*  
- Ensuring a valid `classId` exists  

Attendance sessions and student check-ins are stored in:

- `attendanceSessions` (list of sessions)  
- `attendanceRecords` (mapping session → students present)  

The attendance system can be easily connected to a backend API in future iterations.

# Student View

## 1. Feature Overview

The Student Attendance module allows students to submit attendance codes provided during class meetings or team meetings. Students can enter the provided code in the sidebar interface and view their personal attendance history for both class meetings and team meetings.

## 2. Navigation Flow
### Submit Attendance

From the Student Dashboard, students can click the "Submit Attendance" button to open a right-side sliding sidebar where they can enter attendance codes.

### View Attendance

From the Student Dashboard, students can click the "View Attendance" button to open a right-side sliding sidebar where they can view their attendance plots and statistics for their team if they are team leaders.

## 3. Attendance Submission Sidebar

When the student clicks Submit Attendance, a sidebar appears from the right side of the screen. The rest of the dashboard is blurred for focus.

The sidebar contains three main components:

### A. Class Meeting Attendance

For attendance codes announced by the professor.

Fields:
- Input: “Enter class code…”
- Submit button

Functionality:
- Student enters the code shown in class.
- System validates the code (e.g., active status, matching session).

Upon success, attendance is recorded for that session.

### B. Team Meeting Attendance

For codes provided by team leads during team meetings.

Fields:
- Input: “Enter team code…”
- Submit button

Functionality:
- Works similarly to class meeting attendance but linked to team-level sessions.

### C. Your Attendance Record

This section displays the student’s attendance history.

Two categories:
- Class Meeting Attendance
- Team Meeting Attendance

For each category, the sidebar displays session and status. If attendance history cannot be loaded, the system displays an error message: “Failed to load attendance history.” 