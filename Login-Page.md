# Login Page

The Login Page is the unified authentication entry point for all Conductor users.
It supports email/password login, Google OAuth login, role selection, and secure session handling.
Users must select one of four roles: Professor, TA, Team Lead, Student. The selected role determines user permissions and the dashboard they will access after login.

The following is a list of features:

## 1. User Input Fields

The login page contains the following fields:
- First Name
- Last Name
- Email
- Password
  - Hidden input field
- Role Dropdown
  - Select from Professor / TA / Team Lead / Student

## 2. Additional Options

- Remember me
  - Saves encrypted session token locally
- Forgot password?
  - Redirects to the password reset flow
- Create an account
  - Opens the registration page