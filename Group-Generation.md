

This page allows instructors to configure course-specific skills, view student information, manage teaching assistants, and generate student groups using different algorithms. These tools support group-based coursework and skill-balanced team formation.

Instructors can access this feature from the Staff Dashboard.

---

## 1. Accessing the Page
From the Staff Dashboard, click the **"Group Formation"** button (located next to “Class Configuration” and “Evaluation Rubric”).  
This opens the group-management page.

---

## 2. Page Overview
The page is divided into four main sections:

1. **Define Skills / Tags**  
2. **Students Overview**  
3. **Teaching Assistants**  
4. **Generate Group**

Each section provides tools for organizing skills, reviewing user information, and generating groups based on instructor preferences.

---

# 3. Define Skills / Tags
This section allows instructors to create and assign skill tags that will later be used in group generation.

### Features
- **Skill Name Input**  
  A text field for entering a new skill (e.g., `Java`, `Leadership`, `UI/UX`).

- **Weight Input**  
  A numeric field defining importance. Higher weights influence the smart generation algorithm more strongly.

- **Add Skill Button**  
  Adds a skill to the displayed list.

- **Skill Table**  
  Shows:
  - Skill Name  
  - Weight  
  - Action (delete/edit)

### Purpose
Skill definitions and weights help the Smart Group Generation algorithm produce balanced teams.

---

# 4. Students Overview
This section lists all students who have submitted their self-evaluated skills.

### Table Columns
- **#** — Index  
- **Name** — Student’s full name  
- **Email** — School email  
- **Ratings** — Student-provided skill scores  
  (Example: `Java: 2, JavaScript: 3, HTML: 1`)

### Purpose
This allows instructors to verify which students have completed their skill surveys before groups are generated.

---

# 5. Teaching Assistants
This section lists the course's teaching assistants.

### Table Columns
- **#** — Index  
- **Name** — TA name  
- **Email** — TA contact email

### Purpose
TA information may assist with future group-assignment features.

---

# 6. Generate Group
This section allows instructors to automatically form student groups.

### Features
- **Group Size Input**  
  Enter the number of students per group (e.g., 2, 3, 4).

- **Smart Generate Button**  
  Creates skill-balanced groups by considering:
  - Student skill ratings  
  - Defined skill weights  
  - Even distribution across teams

- **Randomize Generate Button**  
  Creates groups without considering skills or weights.

### Output Table
Once groups are generated, the table displays:
- Student Name  
- Email  
- PID  
- Team Assignment  
- Role  
- TA Assigned (if applicable)

---

# 7. Saving Skills
After adding or modifying skills:

1. Review the list.  
2. Click **Save Skills** to confirm changes.

These skills will be used during Group Generation.

---
