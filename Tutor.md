Here is your rewritten content in **clean, structured Markdown**, following the style of your example while keeping your original meaning.

---

# Tutor Role Documentation

Ticket Queue • Student Connections • FAQ Management

Tutors have a focused workflow: managing assigned student tickets, responding through a chat-style interface, resolving issues, and maintaining a curated FAQ list.

---

## 1. Accessing the Tutor Dashboard

Tutors access their tools through the Staff Dashboard.

### Steps

* From the **Staff Dashboard**, click **Tutor Dashboard**.

### Main Entry Points

1. **Ticket Queue** (Open / Closed Tickets)
2. **Class Directory** (read-only roster)
3. **FAQ Manager**

---

## 2. Page Overview

The Tutor Dashboard contains three core sections:

1. **Ticket Queue** — manage and reply to student support tickets
2. **Class Directory** — read-only, filterable list of students
3. **FAQ Manager** — create and organize common questions/answers

---

# 3. FAQ Manager

Maintain a searchable, curated list of answers to frequent questions to reduce ticket volume.

### Features

* Create, edit, and delete FAQ entries (Question + Answer).
* Reorder entries for priority.
* Search/filter by keyword.
* Safe HTML escaping is applied by default to avoid UI issues.

### Workflow

1. Open **FAQ Manager**.
2. Add or edit entries and save.
3. Students and tutors can reference FAQs when submitting or replying to tickets.

---

# 4. Ticket Queue

This section allows tutors to view only the tickets assigned to them, reply in a chat-style interface, and manage open/closed status.

### Purpose

Provide a focused, personal queue of student support requests routed to the correct tutor.

---

### Features

#### **Open vs Closed Sections**

* **Open Tickets** — expanded by default; shows all active tickets assigned to you.
* **Closed Tickets** — collapsed by default; contains resolved tickets for reference.

#### **Assignment Filtering**

* Tutors see **only tickets assigned to their account** (`assigneeTutorId`).
* Unassigned tickets are hidden unless configured otherwise.

#### **Unread Badges**

* Red counters indicating unread *student* replies.
* Badge clears automatically once the ticket is opened.

#### **Conversation Modal**

* Chat bubbles

  * **Tutor messages**: left-aligned, gray
  * **Student messages**: right-aligned, blue
* Your own messages display as **“You”**.
* Reply input + Send button
* Closed tickets disable reply input entirely.

#### **Resolve Action**

* Clicking **Mark Resolved** closes the ticket.
* Ticket instantly disappears from the Open queue (no page refresh).

---

### Workflow Summary

1. **Open a ticket** → conversation loads; unread replies marked as read.
2. **Send a reply** → chat updates; unread remains cleared.
3. **Mark Resolved** → ticket moves to the Closed section immediately.

---

# 5. Student Ticket Submission (Connecting Students to Tutors)

Students select which tutor to reach out to when submitting a support ticket.

### Flow

1. Student opens **Submit Ticket**.
2. They select **Which tutor do you want to reach out to?**

   * Dropdown shows list of tutors.
3. Student enters Title + Issue Description and submits.
4. The backend stores the `assigneeTutorId`.
5. Ticket appears **only in that tutor’s Open queue**.

### Student–Tutor Visibility Rules

* Tutors see only their own assigned tickets.
* Students see unread badge counts until the ticket is opened.
* Unread logic mirrors the tutor version.

---

# 6. Permissions and Routing

* Tickets are filtered strictly by **assigneeTutorId**.
* Replies store `author_id` and `author_name` for chat alignment and unread counting.
* Closed tickets disable sending replies.
* Attendance or unrelated features are hidden if not part of the tutor’s team membership.

---

# 7. Saving and Sync Behavior

Ticket UI updates immediately:

* Unread badges clear on open.
* Resolve removes the ticket from the Open list instantly.
* Tutor assignment persists automatically.

---

# 8. Troubleshooting

### Unread Badges Not Showing

* Ensure replies include `author_id` and `author_name`.
* Confirm session/local storage keys; optionally enable server-side read tracking.

### Ticket Showing “Unassigned”

* Verify ticket API includes `assigneeTutorName` or Email through a user join.

### Closed Tickets Still Editable

* Ensure modal disables reply input when ticket status is **closed**.
