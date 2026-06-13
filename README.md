# Student Portfolio - MSEC Hub

Student Portfolio is a full-stack web application for managing student profiles, academic achievements, and approval workflows inside an institution. It is built for MSEC-style department and placement workflows where students submit achievements, department admins verify them, and master-level users review institution-wide data.

The project is split into a React frontend and an Express/MySQL backend. The frontend provides dashboards and role-based pages for students, admins, and master users. The backend provides authentication, profile management, achievement management, approvals, and database persistence through Sequelize.

## Table of Contents

- [Project Overview](#project-overview)
- [Main Features](#main-features)
- [Tech Stack](#tech-stack)
- [Project Architecture](#project-architecture)
- [Folder Structure](#folder-structure)
- [User Roles](#user-roles)
- [Application Workflow](#application-workflow)
- [Database Design](#database-design)
- [API Documentation](#api-documentation)
- [Authentication and Authorization](#authentication-and-authorization)
- [Frontend Explanation](#frontend-explanation)
- [Backend Explanation](#backend-explanation)
- [Setup Instructions](#setup-instructions)
- [Running the Project](#running-the-project)
- [Development Commands](#development-commands)
- [Troubleshooting](#troubleshooting)
- [Known Notes](#known-notes)

## Project Overview

The purpose of this project is to maintain a digital portfolio for students. A student can register, log in, update profile details, and add achievements such as certificates, internships, projects, online courses, paper presentations, and hackathons.

Admins can manage department-level review work. They can see students from their department and approve or reject achievements at the department level.

Master users are higher-level users such as principals, secretaries, or placement officers. They can view broader dashboards, student lists, analytics, reports, and placement-level approval information.

## Main Features

- Student registration and login.
- Admin registration and login.
- Master user registration and login.
- JWT-based authentication.
- Role-based access control.
- Student profile management.
- Achievement creation, update, delete, and listing.
- Department-level approval workflow.
- Master/placement-level approval workflow.
- Student dashboard with profile completion and achievement statistics.
- Admin dashboard with department-level data.
- Master dashboard with institution-wide data.
- MySQL database with Sequelize models and migrations.
- Shared Axios API client in the frontend.
- Toast notifications for user feedback.

## Tech Stack

### Frontend

- React 18
- Vite
- React Router DOM
- Axios
- Tailwind CSS
- React Toastify
- React Icons
- Framer Motion
- Recharts
- React CountUp
- Lottie/animation packages

### Backend

- Node.js
- Express.js
- MySQL
- Sequelize ORM
- Sequelize CLI
- JWT authentication
- bcryptjs password hashing
- dotenv environment configuration
- CORS
- nodemon

### Root Tooling

- npm
- concurrently, used to run frontend and backend together

## Project Architecture

The application follows a client-server architecture:

```text
React + Vite frontend
        |
        | Axios HTTP requests
        v
Express.js REST API
        |
        | Sequelize ORM
        v
MySQL database
```

### High-Level Request Flow

1. User interacts with a React page.
2. Page calls a service file from `frontend/src/services`.
3. Service file uses the shared Axios client.
4. Axios sends a request to `http://localhost:3000/api`.
5. Express receives the request in `backend/app.js`.
6. The route file forwards the request to a controller.
7. Middleware validates JWT and role permissions where required.
8. Controller performs business logic.
9. Sequelize reads or writes data in MySQL.
10. Backend returns JSON to the frontend.
11. React updates UI state and shows feedback.

## Folder Structure

```text
student_portfolio-main/
|-- backend/
|   |-- app.js
|   |-- config/
|   |   |-- config.js
|   |   `-- db.js
|   |-- controllers/
|   |   |-- achievement.controller.js
|   |   |-- admin.controller.js
|   |   |-- master.controller.js
|   |   |-- profile.controller.js
|   |   `-- student.controller.js
|   |-- middleware/
|   |   |-- adminMiddleware.js
|   |   |-- authMiddleware.js
|   |   `-- log.js
|   |-- migrations/
|   |-- models/
|   |   |-- Achievement.js
|   |   |-- Admin.js
|   |   |-- Log.js
|   |   |-- Master.js
|   |   |-- Student.js
|   |   `-- index.js
|   |-- routes/
|   |   |-- achievement.routes.js
|   |   |-- admin.routes.js
|   |   |-- master.routes.js
|   |   |-- profile.routes.js
|   |   `-- student.routes.js
|   |-- scripts/
|   |   `-- init-db.js
|   |-- .env
|   `-- package.json
|-- frontend/
|   |-- index.html
|   |-- public/
|   |-- src/
|   |   |-- api/
|   |   |   `-- axiosInstance.jsx
|   |   |-- components/
|   |   |-- pages/
|   |   |   |-- Admin/
|   |   |   |-- Auth/
|   |   |   |-- Master/
|   |   |   `-- Student/
|   |   |-- services/
|   |   |-- App.jsx
|   |   `-- main.jsx
|   |-- tailwind.config.js
|   |-- vite.config.js
|   `-- package.json
|-- package.json
`-- README.md
```

## User Roles

### Student

Students are the primary users of the portfolio system.

Students can:

- Register and log in.
- View their dashboard.
- Update profile information.
- Add achievements.
- Edit and delete achievements they own.
- View achievement approval status.
- Track profile completion.

### Admin

Admins represent department-level authorities.

Admins can:

- Register and log in.
- View department dashboard data.
- View students from their department.
- View student profile details.
- Approve or reject achievements at department level.

### Master

Master users represent higher-level institution roles.

Master users can:

- Register and log in.
- View institution-level dashboard data.
- View all students and achievements.
- Access analytics and reports pages.
- Approve or reject placement-level achievement status.

## Application Workflow

### Student Workflow

1. Student registers with name, email, registration number, and password.
2. Backend validates the request and hashes the password using `bcryptjs`.
3. Student logs in with email and password.
4. Backend returns a JWT token and user data.
5. Frontend stores the token and user in `localStorage`.
6. Student dashboard calls `/api/profile/student`.
7. Backend verifies the token and returns profile and achievement data.
8. Student updates profile details such as department, year, section, CGPA, contact details, links, and bio.
9. Student adds achievements through `/api/achievement/create`.
10. New or edited achievements require approval.
11. Student can see pending approval status from the dashboard and achievement pages.

### Admin Workflow

1. Admin logs in and receives a JWT token with role `admin`.
2. Admin dashboard calls `/api/profile/admin`.
3. Backend returns department-specific information.
4. Admin reviews achievements submitted by students.
5. Admin approves or rejects achievements.
6. Department approval updates `approved_by_department`.

### Master Workflow

1. Master user logs in and receives a JWT token with role `master`.
2. Master dashboard calls `/api/profile/master`.
3. Backend returns institution-wide student and achievement information.
4. Master user views dashboards, approvals, reports, analytics, and student lists.
5. Master approval updates placement-level approval status through achievement approval routes.

## Database Design

The backend uses Sequelize models and migrations to manage MySQL tables.

### Tables

- `students`
- `admins`
- `masters`
- `achievements`
- `logs`

### Student Model

Important fields:

- `id`
- `reg_no`
- `name`
- `gender`
- `fathers_name`
- `date_of_birth`
- `residential_address`
- `email`
- `mobile`
- `parents_mobile_no`
- `aadhar_card_no`
- `password`
- `department`
- `year`
- `section`
- `cgpa`
- `bio`
- `portfolio`
- `github_profile`
- `linkedin_profile`
- `profile_picture`
- `is_verified`
- `verification_token`

Allowed departments:

```text
AI&DS, CSE, CIVIL, EEE, ECE, IT, MECH
```

Allowed years:

```text
I, II, III, IV
```

Allowed sections:

```text
A, B, Not Applicable
```

### Admin Model

Important fields:

- `id`
- `name`
- `email`
- `password`
- `department`

### Master Model

Important fields:

- `id`
- `name`
- `email`
- `password`
- `role`

Allowed master roles in the model:

```text
secretary, principal, placement_officer
```

### Achievement Model

Important fields:

- `id`
- `type`
- `student_id`
- `title`
- `specialization`
- `issued_by`
- `issued_date`
- `approved_by_department`
- `approved_by_placement`

Allowed achievement types:

```text
certificate, online_course, project, internship, paper_presentation, hackathon
```

### Log Model

Important fields:

- `id`
- `approved_by`
- `type`
- `admin_id`
- `student_id`
- `achievement_id`
- `timestamp`

### Model Relationships

```text
Student has many Achievements
Achievement belongs to Student

Student has many Logs
Log belongs to Student

Admin has many Logs
Log belongs to Admin

Achievement has many Logs
Log belongs to Achievement
```

Important Sequelize aliases:

- `studentAchievements`
- `achievementStudent`
- `studentLogs`
- `logStudent`
- `adminLogs`
- `logAdmin`
- `logs`
- `achievement`

## API Documentation

All backend endpoints are served from:

```text
http://localhost:3000/api
```

### Student Auth Routes

Base path:

```text
/api/auth/student
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/register` | Register a student |
| `POST` | `/bulk-register` | Bulk register students |
| `POST` | `/login` | Log in as student |
| `PUT` | `/update-password` | Update student password |

### Admin Auth Routes

Base path:

```text
/api/auth/admin
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/register` | Register an admin |
| `POST` | `/login` | Log in as admin |
| `PUT` | `/update-password` | Update admin password |

### Master Auth Routes

Base path:

```text
/api/auth/master
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/register` | Register a master user |
| `POST` | `/login` | Log in as master user |
| `PUT` | `/update-password` | Update master password |

### Profile Routes

Base path:

```text
/api/profile
```

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/student` | Authenticated student | Get current student profile and achievements |
| `GET` | `/admin/student/:id` | Admin | Get one student profile by ID |
| `GET` | `/admin` | Admin | Get admin profile and dashboard data |
| `GET` | `/master` | Master | Get master profile and dashboard data |
| `PUT` | `/student` | Authenticated student | Update current student profile |
| `PUT` | `/admin` | Admin | Update admin profile |

### Achievement Routes

Base path:

```text
/api/achievement
```

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/create` | Authenticated user | Create an achievement |
| `PUT` | `/update/:id` | Admin, master, or owner | Update an achievement |
| `DELETE` | `/delete/:id` | Admin, master, or owner | Delete an achievement |
| `PATCH` | `/approve/:id` | Admin or master | Approve an achievement |
| `PATCH` | `/reject/:id` | Admin or master | Reject an achievement |
| `GET` | `/get/:id` | Admin, master, or owner | Get achievement by ID |
| `GET` | `/get/student/:student_id` | Admin or master | Get achievements by student ID |
| `GET` | `/get/department/:department` | Admin or master | Get achievements by department |
| `GET` | `/get/students/:department` | Admin or master | Get grouped student achievements by department |
| `GET` | `/get/year/:year` | Master | Get achievements by year |
| `GET` | `/get/class/:department/:year` | Master | Get achievements by department and year |
| `GET` | `/getAll` | Master | Get all achievements |
| `GET` | `/get/all/students` | Master | Get all students grouped with achievements |

## Authentication and Authorization

### Authentication

Authentication is handled using JSON Web Tokens.

1. User logs in.
2. Backend verifies email and password.
3. Password is checked using `bcryptjs`.
4. Backend signs a JWT using `JWT_SECRET`.
5. Frontend stores token in `localStorage`.
6. Axios attaches token to every request:

```http
Authorization: Bearer <token>
```

7. `authMiddleware` verifies the token.
8. Decoded token data is attached to `req.user`.

### Authorization

Role checks are implemented in:

```text
backend/middleware/adminMiddleware.js
```

Middleware functions:

- `isAdmin`: allows users with role `admin` or `master`.
- `isMaster`: allows only users with role `master`.
- `isAdminOrOwner`: allows `admin`, `master`, or the student who owns the achievement.
- `sameDept`: checks whether the user belongs to the requested department unless the user is master.

## Frontend Explanation

The frontend is a Vite React app located in `frontend/`.

### Main Entry Files

- `frontend/src/main.jsx`: mounts the React app.
- `frontend/src/App.jsx`: defines application routes.
- `frontend/src/api/axiosInstance.jsx`: configures the shared Axios instance.

### Frontend Routes

| Route | Page |
| --- | --- |
| `/` | Login |
| `/login` | Login |
| `/register` | Register |
| `/unauthorized` | Unauthorized page |
| `/student/dashboard` | Student dashboard |
| `/student/profile` | Student profile |
| `/student/achievements` | Student achievements |
| `/admin/dashboard` | Admin dashboard |
| `/admin/approvals` | Admin approvals |
| `/admin/students` | Admin student list |
| `/admin/students/:studentId` | Student profile for admin |
| `/master/dashboard` | Master dashboard |
| `/master/approvals` | Master approvals |
| `/master/students` | Master student list |
| `/master/analytics` | Analytics |
| `/master/reports` | Reports |

### API Service Files

Service files are stored in:

```text
frontend/src/services/
```

Files:

- `student.api.service.jsx`
- `admin.api.service.jsx`
- `master.api.service.jsx`
- `achievement.api.service.jsx`

These files keep API calls separate from UI components.

### Axios Configuration

The frontend uses this backend base URL:

```js
baseURL: "http://localhost:3000/api/"
```

If the backend is hosted elsewhere, update:

```text
frontend/src/api/axiosInstance.jsx
```

## Backend Explanation

The backend is an Express app located in `backend/`.

### Server Entry Point

`backend/app.js`:

- Creates the Express app.
- Enables JSON request parsing.
- Enables CORS.
- Mounts route files.
- Starts the server on `PORT`.

Mounted route groups:

```js
app.use("/api/auth/student", studentRoutes);
app.use("/api/auth/admin", adminRoutes);
app.use("/api/auth/master", masterRoutes);
app.use("/api/achievement", achievementRoutes);
app.use("/api/profile", profileRoutes);
```

### Backend Layers

```text
routes -> middleware -> controllers -> models -> database
```

Routes define endpoint paths. Middleware validates authentication and role access. Controllers contain business logic. Models define database tables and relationships. Sequelize communicates with MySQL.

### Database Config

Database connection is configured in:

```text
backend/config/db.js
```

Sequelize CLI migration config is in:

```text
backend/config/config.js
```

## Setup Instructions

### Prerequisites

Install these tools:

- Node.js
- npm
- MySQL Server
- Git, optional

### Install Dependencies

From the project root:

```powershell
npm install
cd backend
npm install
cd ..\frontend
npm install
cd ..
```

### Configure Environment Variables

Create or update:

```text
backend/.env
```

Example:

```env
DB_HOST=localhost
DB_NAME=MSEC
DB_PASS=your_mysql_password
DB_PORT=3306
DB_USER=root
PORT=3000
JWT_SECRET=your_jwt_secret
```

Do not commit real production passwords or secrets.

### Create Database

Open MySQL and run:

```sql
CREATE DATABASE MSEC;
```

The backend development command runs Sequelize migrations before starting.

You can also run the database initializer:

```powershell
cd backend
npm run initdb
cd ..
```

## Running the Project

### Run Frontend and Backend Together

From the root folder:

```powershell
npm run dev
```

This runs:

```text
cd backend && npm run dev
cd frontend && npm run dev
```

Expected URLs:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3000`

### Run Backend Only

From the root folder:

```powershell
npm run backend
```

Or from the backend folder:

```powershell
cd backend
npm run dev
```

### Run Frontend Only

From the root folder:

```powershell
npm run frontend
```

Or from the frontend folder:

```powershell
cd frontend
npm run dev
```

## Development Commands

### Root Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Run backend and frontend together |
| `npm run backend` | Run backend only |
| `npm run frontend` | Run frontend only |
| `npm run build` | Build the frontend |
| `npm test` | Placeholder test command |

### Backend Commands

Run inside `backend/`.

| Command | Description |
| --- | --- |
| `npm run dev` | Run migrations, then start server with nodemon |
| `npm start` | Start server with Node |
| `npm run build` | Install dependencies and run migrations |
| `npm run initdb` | Run database initialization script |

### Frontend Commands

Run inside `frontend/`.

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Build production frontend assets |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

## Troubleshooting

### Backend Fails to Start

Check:

- MySQL server is running.
- `backend/.env` values are correct.
- Database `MSEC` exists.
- Backend port `3000` is free.
- MySQL port matches `DB_PORT`.

### Failed to Fetch Dashboard Data

Common causes:

- Backend is not running.
- Frontend is pointing to the wrong backend URL.
- MySQL is not running.
- Database credentials are wrong.
- JWT token is missing, expired, or invalid.
- User does not exist in the database.
- Migrations were not run.

Useful checks:

```powershell
cd backend
npm run dev
```

Open backend health route:

```text
http://localhost:3000/
```

Expected response:

```text
Server is running!!
```

Then log in again from the frontend to refresh the token.

### Sequelize Migration Errors

Try:

```powershell
cd backend
npx sequelize-cli db:migrate
```

If the database does not exist:

```sql
CREATE DATABASE MSEC;
```

### Login Redirects Back to Login

This normally means the backend returned `401`.

Check:

- `JWT_SECRET` exists in `backend/.env`.
- Token exists in browser `localStorage`.
- Backend and frontend are both restarted after env changes.
- The request includes `Authorization: Bearer <token>`.

### CORS Issues

The backend currently allows all origins:

```js
app.use(cors({ origin: "*" }));
```

This is convenient for local development. In production, restrict this to the deployed frontend domain.

## Known Notes

- Backend `npm run dev` runs migrations before starting `nodemon`.
- Root `npm run dev` depends on `concurrently`.
- The frontend expects the backend at `http://localhost:3000/api/`.
- The backend serves its basic health route at `http://localhost:3000/`.
- Master-only analytics and report pages exist in the frontend, but matching backend route groups should be reviewed before production use.
- Keep Sequelize model enum values and migration enum values aligned before creating a fresh production database.
- The `.env` file should be treated as local configuration and should not contain production secrets in source control.

## Suggested Future Improvements

- Add automated backend and frontend tests.
- Add protected routes for all authenticated frontend pages.
- Add stronger validation for request bodies.
- Add a `.env.example` file.
- Add production deployment instructions.
- Improve API error messages for easier debugging.
- Add pagination and filtering for large student and achievement lists.
