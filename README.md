# XSPARK — Centre-Team and Admin Sign-In

This project implements a front-end demonstration of role-based sign-in for the Community Asset and Youth Mapping prototype.

## Files
- `index.html` — responsive sign-in page and role-specific dashboards.

## Run locally
1. Download or clone this project.
2. Open `index.html` in a browser.
3. Sign in with one of the demo accounts below.

## Demo accounts

| Role | Username | Password |
|---|---|---|
| Centre Team | `centre_demo` | `centre123` |
| Admin | `admin_demo` | `admin123` |

## Implemented behaviour

- Validates the demo username and password and displays an error for invalid credentials.
- Displays the signed-in username and role after successful sign-in.
- Shows only the Centre-Team dashboard to the Centre Team demo account.
- Shows only the Admin dashboard to the Admin demo account.
- Centre-Team-specific action: add a community resource to the demo list.
- Admin-specific action: enter and save centre setup details in the demo interface.
- Provides a Sign Out button that returns the user to the sign-in screen and clears the demo session.
- Uses responsive layouts for mobile and desktop.

## Suggested verification

1. Sign in as `centre_demo` / `centre123`. Confirm that the role badge says **Centre Team**, the Centre-Team dashboard appears, and the Add Resource action works.
2. Sign out. Confirm that the sign-in form returns.
3. Sign in as `admin_demo` / `admin123`. Confirm that the role badge says **Admin**, the Admin dashboard appears, and the Centre Setup action works.
4. Try an incorrect password and confirm that an error message appears.

## Security note

This is a front-end classroom prototype. Demo credentials are visible in JavaScript and are not secure authentication. A production application must use server-side authentication, password hashing, secure sessions and server-enforced role permissions.
