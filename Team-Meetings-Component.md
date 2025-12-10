# Team Meetings Component

The **Team Meetings** component allows team leaders to schedule, manage, and track recurring meetings and tasks for their group. Students and other roles can view the scheduled events but cannot create or edit them unless they have leader privileges.

## Accessing the Component

From the Dashboard, click **Profile** → The Team Leader section is available under the main content area.

## Component Overview

The component contains the following sections:

### 1. Header Navigation

* **Brand**: Displays `Conductor App`.
* **Back to Dashboard Button**: Returns the user to their role-specific dashboard.
* **Profile Dropdown**: Shows profile picture; on hover, displays links to `Profile` and `Log Out`.
* **Log Out**: Clears local storage and redirects to the login page.

### 2. Team Leader Section

Visible only to users with the **team_lead** role. Students do not see the event form.

#### Event Form

* **Title**: Input for meeting or task name.
* **Type**: Dropdown to select `Meeting` or `Task / Deadline`.
* **First Occurrence**: Datetime picker for the initial schedule.
* **Repeat Weekly**: Checkbox to repeat event weekly.
* **Audience Tag**: Select `Whole team` or `Specific member`.
* **Notes / Description**: Text area for additional details.
* **Add Event Button**: Submits the form to create an event.

#### Event List

* Shows all scheduled group events in a card-like format.
* Each event displays:

  * **Title and type**
  * **Date and time** (formatted locally)
  * **Repeat information**
  * **Audience**
  * **Notes**

### 3. Role-Specific Behavior

* **Team Leader**: Can add, edit, and manage events.
* **Student / Other roles**: Can only view scheduled events; the form is hidden.

### 4. Event Form Behavior

* On form submission:

  * A new event item is dynamically added to the events list.
  * Form inputs are cleared automatically.
* Repeat weekly events are indicated in the display.
* Event audience is clearly labeled.

### 5. Profile Dropdown Interaction

* Hover over the profile image to show dropdown.
* Moving the cursor away hides the dropdown with a short delay.

### 6. Navigation Behavior

* **Back to Dashboard** button redirects based on role:

  * `professor` → Professor Dashboard
  * `Teaching Assistant` → TA Dashboard
  * `team_lead` → Team Lead Dashboard
  * `student` → Student Dashboard
