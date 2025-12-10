
## Professor View Documentation

The Class Directory serves as the centralized hub for instructors and course staff to manage class-related information, deadlines, and team structures. Professors can use this page to review the course overview, maintain calendar deadlines, update staff information, and manage team formations.

The following is a list of all features: 

### 1. Accessing the Class Directory

From the Staff Dashboard, click the first card labeled “Class Directory”.
This opens the class-specific directory page containing the overview, calendar, staff info, and team sections.

### 2. Page Layout Overview

The Class Directory page includes the following major sections:
- Class Overview
- Course Calendar
- Deadline Management (Add/Edit/Delete)
- Instructor / TA / Tutor Information
- Team Information

Each section is detailed below.

### 3. Class Overview

Located at the top of the page, this section provides basic course metadata:
- Course Title & Directory Name (e.g., CSE 210 · Directory)
- Current Term (e.g., FA25)
- Number of Support Staff
- A text field where instructors may summarize course goals, policies, or guidelines.

This information is fetched and displayed automatically from backend APIs.

### 4. Course Calendar

The Course Calendar allows professors to view and manage all class deadlines in a Canvas-style monthly calendar UI.

Features include: 
- Month Navigation
- Move between months using ‹ › arrows
- Jump back to the current date using the “today” button
- Event Display
- Deadlines appear on their respective dates

Each event displays:
- Time
- Title
- Event type indicator (e.g., Assignment, Other)
- Click to View/Delete
- Add to Google Calendar Integration
- A one-click button exports deadlines into the instructor's Google Calendar.

### 5. Deadline Management
#### Add Deadline
Located directly below the calendar, the Add Deadline interface allows instructors to create new deadlines.
Add Deadline Form: 
- Title (e.g., HW3 Draft)
- Details / Description (optional)
- Event Type (Assignment / Other / Exam / etc.)
-Due Date & Time Picker
- Save Event Button
Once saved, the new event immediately appears on the calendar and in the Upcoming Deadlines list.

#### Upcoming Deadlines Sidebar

The upcoming deadlines are displayed on the right side
Each deadline card shows:
- Title
- Due date and time
- Event type tag
- Optional description
- Edit
  - Opens the event editing interface with pre-filled existing data.
- Remove
  - Deletes the event from both the calendar and the database.

### 6. Instructor, TA, and Tutor Information

This section lists all instructional staff involved in the course. Instructor/TA/Tutor Info are loaded from backend.
Displays:
- Instructor name
- Pronouns
- Contact information
- Office hours / availability
- Profile avatar
Each staff card is visually grouped under its corresponding header.

### 7. Teams

The Teams section lists all project groups within the class.
Each team entry shows:
- Team name
- Assigned members
This section allows instructors to quickly look up team compositions for grading or mentoring purposes.

## Student View Documentation

The Class Directory provides students with a centralized hub containing course information, instructor contact details, peer listings, and a complete class calendar. This section helps students stay informed about class logistics, deadlines, and community structure.

The following is a list of all features: 

### 1. Accessing the Student Class Directory

From the Student Dashboard, click the first card labeled “Class Directory”.
This opens the Class Hub interface where students can navigate between:
- Class Overview
- Class Directory
- Calendar
A permanent sidebar on the left allows quick switching between these pages.

### 2. Page Layout Overview

The student version of the Class Directory contains:
- Class Overview (course metadata + instructor/staff info)
- Class Directory (searchable, filterable list of all enrolled users)
- Calendar (Canvas-style event viewer)
Each section is detailed below.

### 3. Class Overview

The Class Overview page is where students see key course information and learn how to contact instructional staff.

Section Components: 
- Course Header
- Course name (e.g., CSE 210 · Directory)
- Current term (e.g., FA25)
- Number of support staff
- Course description or expectations (maintained by course staff)

Instructor Section
Shows instructor contact details, including:
- Name
- Pronouns
- Email address(es)
- Office hours / availability
- Profile avatar

Teaching Assistants
- Displays TA contact channels and availability
- Pronouns
- Contact info (email)
- Office hours

Tutors
- Tutor names
- Pronouns
- Contact info
- Office hours / specialty help areas

These sections allow students to quickly identify the appropriate staff member for questions, grading concerns, or office hour visits.

### 4. Class Directory (People List)

The Class Directory tab allows students to browse and search the entire class roster.

Key Features
#### A. Category Tabs

Students can filter by predefined roles:
- Everyone
- Instructor
- TA
- Tutor
- Students

These tabs instantly reload the list to show only matching roles.

#### B. Search Bar

Students can search by:
- Name
- Partial name
- Typing real-time updates the list

#### C. Role-Based Filter Dropdown

An additional dropdown lets students refine results by:
- Students
- Instructor
- TA
- Tutor
- All roles

This provides an extra layer of filtering beyond the tabs.

#### D. Directory List Layout

Each entry includes:
- Avatar
- Full Name
- Section (e.g., CSE 210 · FA25)
- Role Badge (Student / TA / Tutor / Instructor)

This list helps students identify group members, find peers for collaboration, or locate contact information for staff.

### 5. Calendar

The student calendar provides a complete view of all class deadlines and events.

Display Features:
- Month View with Canvas-style layout
- Navigation arrows for switching months
- Today button for jumping back to the current date

Events appear with:
- Time
- Title
- Event type (e.g., Assignment)
- Filters

A dropdown allows students to filter displayed events:
- All events
- Assignments
- Exams
- Other types (depending on staff-defined event types)

Export to Google Calendar: 
- Students can click a single button to add all visible deadlines to their personal Google Calendar.

### 6. Upcoming Deadlines Section

Located below the calendar, this list shows chronological upcoming deadlines.

Each deadline card includes:
- Title
- Due date + time
- Event type badge
- Optional description

This helps students see their queue of tasks without needing to search inside the calendar.