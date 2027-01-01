# XSPARK — Centre-Team and Admin Sign-In

This folder contains the implementation for **Subtask 5: Add centre-team and admin sign-in** in the Community Asset and Youth Mapping prototype.

## Files
- `index.html` — complete responsive demo with HTML, CSS and JavaScript.

## Run locally
1. Download or clone this project folder.
2. Open `index.html` in a browser.
3. Use one of the demo accounts below.

## Demo accounts
| Role | Username | Password |
|---|---|---|
| Centre Team | `centre_demo` | `centre123` |
| Admin | `admin_demo` | `admin123` |

## Features
- Separate Centre-Team and Admin demo sign-ins.
- Visible signed-in username and role.
- Centre-Team dashboard with community resource categories and an add-resource demo.
- Admin-only Centre Setup panel.
- Invalid-login message and sign-out button.
- Responsive layout for mobile and desktop.

## Suggested GitHub Pull Request
**Branch:** `feature/centre-admin-signin`  
**PR title:** `Add centre-team and admin demo sign-in`  

**PR description:**
- Added separate demo accounts for Centre Team and Admin.
- Added role-based dashboard visibility and role indicator.
- Added Centre-Team resource directory and demo add-resource interaction.
- Added Admin-only Centre Setup form.
- Added invalid-login handling and sign-out.
- Tested both roles and the sign-out flow in a browser.

## Important security note
This is a front-end classroom prototype. The demo credentials are visible in JavaScript and are not secure authentication. A production application must use server-side authentication, password hashing, secure sessions and server-enforced role permissions.
