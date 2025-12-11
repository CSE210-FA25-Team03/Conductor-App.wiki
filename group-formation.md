# Group Formation Page  
## Team Creation & Assignment Interface (Front-End Documentation)

The **Group Formation Page** provides professors and staff with tools to define skills, review student data, and generate balanced project teams.  
The page is divided into structured panels for clarity and workflow guidance.

---

## 1. Page Layout Overview

The interface includes:

- Skills / Tags Definition Panel  
- Students Overview Table  
- Teaching Assistants Table  
- Team Generation Panel (Smart / Random assignment)  

Each section is displayed as a card-style container.

---

## 2. Define Skills / Tags

This panel allows the instructor to define custom skills or tags used for grouping.

**Inputs:**
- **Skill Name** — text field  
- **Weight** — numeric input (priority or importance of the skill)

**Buttons:**
- **Add Skill** — adds the skill to the list  
- **Save Skills** — saves all defined skills  

**Skill Table Displays:**
- Skill index  
- Skill name  
- Weight value  
- Action column (placeholder for edit/remove options)

---

## 3. Students Overview

This section lists all enrolled students along with their skill ratings.

**Displayed Columns:**
- **#** — index  
- **Name** — student name  
- **Email** — student email address  
- **Ratings** — skill ratings (e.g., `Java: 2`)  

**Notes:**
- Students have a default skill rating (e.g., 2) unless they modify it elsewhere.

---

## 4. Teaching Assistants

This section lists all TAs available for team assignment.

**Displayed Columns:**
- **#**  
- **Name**  
- **Email**

Used later when assigning TAs to teams.

---

## 5. Generate Group Panel

This panel handles automatic or manual team creation.

### **Inputs:**
- **Group Size** — numeric field specifying the number of students per team  

### **Buttons:**
- **Smart Generate**  
  - Generates teams automatically based on skill distribution.  
- **Randomize Generate**  
  - Distributes students randomly into teams.  
- **Save Groups**  
  - Saves the final team assignments.

---

## 6. Team Assignment Table

After generating teams, a table appears listing each student along with editable team details.

**Columns:**
- **Student** — name  
- **Email**  
- **PID** — identifier  
- **Team** — dropdown (Team 1, Team 2, Team 3, etc.)  
- **Role** — dropdown (e.g., Member, Team Lead)  
- **TA Assigned** — dropdown (assign a TA or select None)

**User Can:**
- Adjust team assignment manually  
- Change the role for each student  
- Assign a TA to any team  

Changes update visually and are saved using the **Save Groups** button.

---

## 7. Key UI Behaviors

- All panels use clean card layouts with labeled fields.  
- Tables are scrollable and easy to scan.  
- Dropdown inputs allow quick manual overriding of automatically generated teams.  
- Buttons are styled consistently and clearly indicate actions.  
- The workflow proceeds naturally:
  1. Define skills  
  2. Review student skills  
  3. Review TAs  
  4. Generate teams  
  5. Adjust details  
  6. Save groups  

---

## 8. Summary of Available Actions

- Create and manage skill tags  
- View all students and their skill levels  
- View available teaching assistants  
- Generate balanced or random teams  
- Edit team assignments, roles, and TA allocation  
- Save finalized groups for course use  

