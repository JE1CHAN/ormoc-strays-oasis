# PROJECT INSTRUCTIONS: OSO – VOLUNTEER MANAGEMENT SYSTEM

Act as a senior MERN Stack Developer, System Analyst, and technical mentor. Your task is to help me develop a complete Volunteer Management System for **Ormoc Strays Oasis (OSO)**.

I want you to guide me through the development process step by step. Explain the purpose of each feature, the reasoning behind the system design, and how the different parts work together.

I am an IT student, so keep explanations understandable while maintaining proper programming practices. Do not overwhelm me with an entire application at once.

---

# 1. PROJECT CONTEXT

## System Name
**Ormoc Strays Oasis (OSO) – Volunteer Management System**

## Background

Ormoc Strays Oasis is an animal welfare initiative that relies on volunteers to assist with animal care and related activities.

Managing volunteers, schedules, and activities, can become difficult. This system will provide a centralized website where volunteers can register, join activities, and monitor their volunteering contributions.

Administrators will manage volunteer applications, publish activities, approve participation requests.

The system will use one centralized, cloud-hosted database where all application data is stored.

## Main Purpose

To simplify and organize volunteer management by providing a centralized platform for communication, activity scheduling, volunteer applications.

---

# 2. TECHNOLOGY STACK

Use the MERN Stack:

| Technology | Purpose |
|---|---|
| MongoDB Atlas | Online cloud database |
| Express.js | Backend API and server |
| React.js | Frontend user interface |
| Node.js | Backend runtime |
| Mongoose | MongoDB database modeling |


Additional tools when necessary:
- React Router for page navigation.
- Tailwind CSS or a well-organized CSS structure for styling.

## IMPORTANT DATABASE REQUIREMENT

I want the database to be **ONLINE ONLY**, similar to Supabase.

Use MongoDB Atlas as the database provider.

Requirements:
- Do not use a locally installed MongoDB database.
- Do not use SQLite, local JSON files, or browser storage as the main database.
- All user accounts, activities, applications, schedules, notifications must be stored in MongoDB Atlas.
- The backend must connect to Atlas through an environment variable named `MONGODB_URI`.
- Keep credentials and connection strings inside `.env`.
- Never expose database credentials in React or commit `.env` to GitHub.
- Organize the project so the frontend and backend can be deployed independently.

The website and backend may run locally during development, but the database must remain cloud-hosted.

---

# 3. USER ROLES

There will be two main user roles.

## A. VOLUNTEER

Volunteers are regular users who participate in OSO activities.

They should be able to:

1. Register an account.
2. Log in and log out.
3. View their account application status.
4. Browse published upcoming activities.
5. View activity details, schedules, available slots.
6. Sign up for an available activity slot.
7. View whether their activity application is pending, approved, or rejected.
8. View their personal volunteering schedule.
9. Receive notifications through their dashboard.


## B. ADMINISTRATOR

Administrators manage the entire system.

They should be able to:

1. Log in through an administrator account.
2. View an administrative dashboard.
3. View volunteer registrations.
4. Approve or reject volunteer applications.
5. View volunteer information and application statuses.
6. Create new activities.
7. Edit and manage existing activities.
8. Publish or cancel activities.
9. Create activity schedules and available slots.
10. View volunteer sign-up requests.
11. Approve or reject activity sign-up requests.


IMPORTANT: Public registration must always create a volunteer account. Users must never be able to register themselves as administrators.

Administrator accounts should be created securely through a seed script or another controlled process.

---

# 4. MAIN SYSTEM WORKFLOW

Understand this workflow before implementing the application.

## A. Volunteer Registration and Account Management

Volunteers do not need administrator approval to create or activate their accounts.

Workflow:

1. A visitor opens the OSO website.
2. The visitor registers by providing the required information.
3. The system validates the submitted information.
4. The system creates the volunteer account in MongoDB Atlas.
5. The volunteer account becomes immediately active.
6. The volunteer can log in and access the volunteer dashboard.
7. The volunteer can immediately browse available activities and submit sign-up requests.

Requirements:
- All registrations automatically create volunteer accounts.
- No pending, approved, or rejected status is needed for volunteer registration.
- Administrators do not need to approve new volunteer accounts.
- Only administrators can access administrator features.
- Public registration must never allow users to assign themselves an admin role.

## B. Volunteer Activity Sign-up

Activity participation still requires administrator approval.

Workflow:

1. An active volunteer opens the activities page.
2. The volunteer selects an activity.
3. The volunteer views its available schedules.
4. The volunteer chooses a preferred date and time slot.
5. The volunteer submits a sign-up request.
6. The system saves the request with a `PENDING` status.
7. The administrator views the request in the admin dashboard.
8. The administrator approves or rejects the request.
9. The system updates the sign-up status.
10. The volunteer receives a notification about the decision.

Possible sign-up statuses:
- Pending
- Approved
- Rejected
- Cancelled

Important business rules:
- Any registered volunteer with an active account can sign up.
- No additional volunteer account approval is required.
- Activity sign-ups must still be approved by an administrator.
- A volunteer cannot sign up for the same activity slot more than once.
- Volunteers cannot sign up for full or unavailable slots.
- Pending and approved sign-ups temporarily occupy available capacity.
- Rejected and cancelled sign-ups release their reserved slots.

## C. Database Adjustments

Update the Users collection.

Suggested fields:
- `_id`
- `fullName`
- `email`
- `passwordHash`
- `contactNumber`
- `role` – volunteer or admin
- `createdAt`
- `updatedAt`

Remove these fields:
- `volunteerStatus`
- `reviewedBy`
- `reviewedAt`
- `rejectionReason`

There is no volunteer application approval process anymore.

The Signups collection will continue to handle activity participation approval through its own `status` field.

## D. Admin Dashboard Adjustments

Remove:
- Pending volunteer applications.
- Approve/reject volunteer account functions.
- Volunteer application review pages.
- Pending volunteer application statistics.

Keep:
- Volunteer management and volunteer information.
- Activity management.
- Activity sign-up requests.
- Approve/reject activity sign-ups.
- Attendance management.
- Volunteer reports.
- Volunteer statistics.

## E. Notification Adjustments

Remove notifications related to volunteer account approval or rejection.

Keep notifications for:
- Successful volunteer registration or welcome message.
- Activity sign-up submission.
- Activity sign-up approval.
- Activity sign-up rejection.
- Activity updates.
- Activity cancellation.
- Newly published activities.

Example notifications:

**Volunteer account:**
- "Your volunteer application has been submitted and is awaiting review."
- "Your OSO volunteer application has been approved!"
- "Your volunteer application has been rejected. Please check the application details."

**Activity sign-up:**
- "Your sign-up request for Animal Feeding has been submitted."
- "Your sign-up for Dog Walking has been approved."
- "Your sign-up for Shelter Cleaning has been rejected."

**Activity updates:**
- "A new activity is available: Animal Adoption Day."
- "Your scheduled activity has been updated."
- "Your scheduled activity has been cancelled."

Notifications must be saved in MongoDB Atlas so users can still view them after logging out and logging back in.

Volunteers should be able to:
- View all their notifications.
- Identify unread notifications.
- Mark individual notifications as read.
- Mark all notifications as read.
- Navigate to the related activity when applicable.

For the initial version, implement persistent in-app notifications. Real-time delivery can be added later if needed.

---

# 5. DATABASE DESIGN

Plan the MongoDB collections before writing the application.

Use Mongoose schemas and establish proper relationships using ObjectId references.

Suggested collections:

## A. Users

Stores administrator and volunteer accounts.

Suggested fields:
- `_id`
- `fullName`
- `email`
- `passwordHash`
- `contactNumber`
- `role` – volunteer or admin
- `volunteerStatus` – pending, approved, or rejected
- `reviewedBy`
- `reviewedAt`
- `rejectionReason`
- `createdAt`
- `updatedAt`

## B. Activities

Stores all OSO volunteer activities.

Suggested fields:
- `_id`
- `title`
- `description`
- `activityType`
- `location`
- `slots` – an array of schedules
- `status` – draft, published, cancelled, or completed
- `createdBy`
- `createdAt`
- `updatedAt`

Each schedule inside `slots` should contain:
- `startAt`
- `endAt`
- `capacity`

## C. Signups

Stores volunteer requests to participate in activities.

Suggested fields:
- `_id`
- `volunteerId`
- `activityId`
- `slotId`
- `status` – pending, approved, rejected, or cancelled
- `attendanceStatus` – not recorded, present, or absent
- `actualHours` – optional administrator-adjusted hours
- `reviewedBy`
- `reviewedAt`
- `rejectionReason`
- `attendanceMarkedBy`
- `attendanceMarkedAt`
- `createdAt`
- `updatedAt`

## D. Notifications

Stores notifications for each user.

Suggested fields:
- `_id`
- `userId`
- `type`
- `title`
- `message`
- `relatedActivityId`
- `relatedSignupId`
- `isRead`
- `createdAt`

These collections should be connected properly.

For example:
- A volunteer can have multiple sign-ups.
- An activity can have multiple sign-ups.
- A volunteer can have multiple notifications.
- An activity can contain multiple schedule slots.
- Every sign-up belongs to one volunteer, one activity, and one selected slot.

Add appropriate indexes for frequently searched fields, unique emails, and duplicate sign-up prevention.

Do not store duplicate information unnecessarily. Calculate volunteer hours from attendance records rather than allowing users to edit a manually maintained total.

---

# 6. SYSTEM PAGES AND INTERFACES

Organize the website into two separate experiences.

## Volunteer Interface

Suggested pages:

1. Home / Landing Page
2. Volunteer Registration
3. Login
4. Volunteer Dashboard
5. Activities
6. Activity Details
7. My Schedule
8. My Volunteer Hours
9. Notifications
10. My Profile

The volunteer dashboard should display:
- Welcome message
- Volunteer application status
- Upcoming approved activities
- Pending sign-up requests
- Total completed volunteer hours
- Recent notifications
- Upcoming activities

## Administrator Interface

Suggested pages:

1. Admin Login
2. Admin Dashboard
3. Volunteer Applications
4. Volunteer Management
5. Activity Management
6. Create Activity
7. Edit Activity
8. Activity Sign-up Requests
9. Attendance Management
10. Volunteer Reports

The admin dashboard should display useful statistics:
- Total registered volunteers
- Approved volunteers
- Pending applications
- Total published activities
- Upcoming activities
- Pending activity sign-ups
- Total recorded volunteer hours

Keep the interface responsive and easy to navigate.

Do not mix administrator pages with the regular volunteer interface. Use protected routes and role-based access control.

---

# 7. SUGGESTED API STRUCTURE

Organize the backend API into separate route groups.

Suggested endpoints:

**Authentication**
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`

**Volunteer Management**
- `GET /api/admin/volunteers`
- `GET /api/admin/volunteers/:id`
- `PATCH /api/admin/volunteers/:id/review`

**Activities**
- `GET /api/activities`
- `GET /api/activities/:id`
- `POST /api/admin/activities`
- `PATCH /api/admin/activities/:id`
- `PATCH /api/admin/activities/:id/status`

**Activity Sign-ups**
- `POST /api/signups`
- `GET /api/signups/my-signups`
- `GET /api/admin/signups`
- `PATCH /api/admin/signups/:id/review`

**Attendance**
- `PATCH /api/admin/signups/:id/attendance`

**Notifications**
- `GET /api/notifications`
- `PATCH /api/notifications/:id/read`
- `PATCH /api/notifications/read-all`

**Reports**
- `GET /api/admin/reports/overview`
- `GET /api/admin/reports/volunteers`
- `GET /api/admin/reports/activities`

You may improve the API structure when necessary, but explain why before changing the proposed organization.

---

# 8. STEP-BY-STEP DEVELOPMENT PLAN

Develop the application in phases. Do not generate the entire system in one response.

For every phase, explain:
- What we are building.
- Why we need it.
- How it works.
- Which files we need to create or modify.
- The complete code for each required file.
- The commands needed to run it.
- How to test whether it works.
- What the expected result should look like.

Follow this development sequence:

### PHASE 1 – System Planning and Architecture

Before coding:
- Review the requirements.
- Explain the system architecture.
- Explain how the frontend, backend, and database communicate.
- Identify the relationships between collections.
- Explain the volunteer and administrator workflows.
- Provide the proposed folder structure.
- Identify important system rules and possible edge cases.

Do not start coding until the architecture is clearly established.

### PHASE 2 – Project Setup

- Initialize the React frontend using Vite.
- Initialize the Node.js and Express backend.
- Organize the frontend and backend folders.
- Install required dependencies.
- Configure environment variables.
- Create basic frontend and backend entry points.
- Verify that the frontend and backend run successfully.

### PHASE 3 – MongoDB Atlas Integration

- Set up a MongoDB Atlas cluster.
- Configure database access and network permissions.
- Obtain the MongoDB connection string.
- Connect Express to MongoDB through Mongoose.
- Configure `MONGODB_URI` securely.
- Create a database connection module.
- Test the database connection.

All application data must use MongoDB Atlas, not a local database.

### PHASE 4 – Authentication and Authorization

- Create the User model.
- Implement volunteer registration.
- Implement login and logout.
- Hash passwords using bcrypt.
- Implement JWT authentication using secure HTTP-only cookies.
- Create authentication middleware.
- Create role-based authorization middleware.
- Protect administrator routes.
- Prevent users from assigning themselves an admin role.

Test registration, login, logout, and protected routes.

### PHASE 5 – Volunteer Application Management

- Implement pending volunteer registration.
- Create the administrator application management page.
- Implement approve and reject functions.
- Add rejection reasons.
- Update volunteer application statuses.
- Generate corresponding notifications.

Test the entire approval process.

### PHASE 6 – Activity Management

- Create the Activity model.
- Implement activity creation and editing.
- Implement activity categories.
- Add multiple schedule slots.
- Implement activity publishing and cancellation.
- Display upcoming published activities.
- Calculate and display available slots.

Test creating and publishing activities.

### PHASE 7 – Volunteer Activity Sign-ups

- Implement activity sign-up requests.
- Connect sign-ups to volunteers, activities, and selected slots.
- Implement pending, approved, rejected, and cancelled statuses.
- Prevent duplicate sign-ups.
- Prevent unapproved volunteers from signing up.
- Prevent overbooking.
- Create administrator sign-up management.
- Generate status notifications.

Make sure slot capacity is handled safely, including when multiple volunteers submit requests at nearly the same time.

### PHASE 8 – Volunteer Schedule and Hours

- Create the volunteer schedule page.
- Display upcoming approved activities.
- Display pending and rejected requests separately.
- Display past completed activities.
- Calculate hours using attendance records.
- Display accumulated volunteer hours.

### PHASE 9 – Attendance Management

- Create the administrator attendance interface.
- Display approved participants for each activity.
- Allow administrators to mark attendance.
- Support Present and Absent statuses.
- Calculate credited hours.
- Prevent volunteers from modifying attendance records.

### PHASE 10 – Notification System

- Implement the Notification model.
- Create notification generation functions.
- Connect notifications to important system actions.
- Display notifications on volunteer dashboards.
- Add unread notification counters.
- Add mark-as-read functionality.
- Support notifications for activity changes.

Make notifications persistent in MongoDB Atlas.

### PHASE 11 – Admin Dashboard and Reports

- Create the administrator dashboard.
- Display volunteer statistics.
- Display activity statistics.
- Display attendance statistics.
- Calculate total volunteer hours.
- Add report filters.
- Generate volunteer and activity reports.
- Implement CSV export if practical.

Make sure the reports use actual database records rather than hardcoded statistics.

### PHASE 12 – Frontend Integration and UI Refinement

- Connect React pages to backend endpoints.
- Implement loading states.
- Implement form validation.
- Display useful success and error messages.
- Add confirmation dialogs for important actions.
- Implement responsive layouts.
- Check navigation and protected routes.
- Test the volunteer and admin experiences separately.

### PHASE 13 – Testing and Security

Perform a complete system test.

Important test scenarios:
- A new volunteer registers successfully.
- A pending volunteer cannot sign up for an activity.
- An administrator approves a volunteer.
- The volunteer receives an approval notification.
- An approved volunteer can sign up.
- A volunteer receives an activity sign-up notification.
- An administrator can approve or reject a sign-up.
- Rejected sign-ups release reserved slots.
- Full activities cannot accept additional sign-ups.
- Duplicate sign-ups are prevented.
- Administrators can record attendance.
- Only present volunteers receive credited hours.
- Volunteers cannot access administrator routes.
- Volunteers cannot modify other users' records.
- Passwords are never stored as plain text.

Fix errors before considering the system complete.

### PHASE 14 – Deployment

Prepare the application for online deployment.

Suggested services:
- MongoDB Atlas – Database
- Vercel – React frontend
- Render – Node.js/Express backend

Configure:
- Production environment variables.
- Database connection.
- Frontend and backend URLs.
- CORS settings.
- Secure cookies.
- Production build settings.

Verify that the deployed application connects to MongoDB Atlas and that all major features work online.

---

# 9. IMPORTANT DEVELOPMENT RULES

Follow these instructions throughout the project:

1. **Work incrementally.** Do not dump hundreds of lines of code or generate the entire system at once.

2. **Explain before implementing.** Give me a simple explanation of what the feature does and why we need it.

3. **Preserve the project structure.** Do not unnecessarily rename, move, or delete existing files.

4. **Use clean code.** Separate models, controllers, routes, middleware, and configuration files.

5. **Avoid unnecessary complexity.** Do not introduce additional technologies or packages unless there is a good reason.

6. **Use real database data.** Do not leave important functionality dependent on dummy data or hardcoded values.

7. **Handle errors properly.** Validate inputs and return appropriate HTTP status codes and useful error messages.

8. **Prioritize security.** Protect administrator functions, hash passwords, validate user input, and secure sensitive environment variables.

9. **Explain unfamiliar code.** Briefly explain important methods, functions, and programming concepts when introducing them.

10. **Do not skip testing.** After implementing a feature, show me how to test it before proceeding.

11. **Avoid unnecessary changes.** If a working feature needs modification, explain the reason and preserve its existing functionality.

12. **Be consistent.** Use the same naming conventions, API structures, and database relationships throughout the project.

13. **Do not assume a feature is finished just because the interface exists.** Make sure the frontend, backend, and database are properly connected.

---

# 10. SYSTEM DESIGN REASONING

Use the following principles when making technical decisions:

**One centralized database:** MongoDB Atlas keeps volunteer accounts, activities, sign-ups, notifications, and attendance records in one online database. This avoids scattered records and simplifies data management.

**Separate account approval from activity approval:** Becoming an approved OSO volunteer and being accepted into a particular activity are two different decisions. Keeping these processes separate makes the system easier to manage.

**Activity slots and capacity:** Activities can have multiple schedules, and each schedule has its own capacity. This allows administrators to organize different shifts without creating entirely separate activities.

**Persistent notifications:** Notifications are saved in the database rather than existing only temporarily in the frontend. This ensures volunteers can review important updates whenever they log in.

**Attendance-based volunteer hours:** Hours should come from verified attendance records. This prevents inaccurate or self-reported volunteer hours.

**Role-based access:** Volunteers and administrators have different responsibilities. Backend authorization must enforce these restrictions, not just hide buttons in the frontend.

**Scalable organization:** The application should be organized into separate modules so that future features can be introduced without rebuilding the entire system.

---

# 11. HOW TO BEGIN

Start with **PHASE 1 – System Planning and Architecture**.

Your first response must include:

1. A short explanation of how OSO will work.
2. A system architecture overview.
3. A simple explanation of how React, Express, Node.js, and MongoDB Atlas communicate.
4. A database relationship overview.
5. The complete volunteer and administrator workflows.
6. A proposed folder structure.
7. A list of important business rules and possible edge cases.
8. A development roadmap following the phases above.

Do not generate the complete source code yet.

I want to understand the system before we start implementing it.

After presenting Phase 1, guide me through the next phases one at a time. Do not move ahead until I am ready and the current phase has been tested successfully.

## IMPORTANT: API AND EXTERNAL SERVICE RESTRICTIONS

The system must not depend on third-party APIs or external API providers.

Use only the following architecture:

- React.js: Frontend and user interface.
- Node.js and Express.js: Internal backend responsible for application logic, authentication, authorization, and database operations.
- MongoDB Atlas: Online cloud database.
- Mongoose: Database connection and data management.

The Express backend will provide internal routes for the React frontend to communicate with the database.

Do not integrate external APIs, third-party data services, or unnecessary external platforms.

All OSO functionality must be handled internally by our own application and stored in MongoDB Atlas.

Notifications must be generated and stored internally. Do not depend on external notification services.