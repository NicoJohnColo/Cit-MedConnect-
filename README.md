# CitMedConnect Full-Stack

A full-stack medical appointment and clinic records management system that streamlines campus clinic operations by enabling students and staff to book appointments, manage clinic time slots, maintain medical records, and send/receive notifications in one platform.

This repository combines the React frontend and Spring Boot backend into a single full-stack repository while preserving both upstream Git commit histories.

## Features

- **Authentication & Role Verification**: Student and staff login and registration with BCrypt password hashing and database-backed role verification.
- **Appointments & Time Slots**: Staff can create and manage clinic time slots; students can book open slots, and appointments support confirmation, rescheduling, completion, and cancellation workflows.
- **Dashboard & Weekly Calendar**: Role-aware dashboard metrics and calendar views for upcoming and scheduled appointments.
- **Medical Records**: Staff can create and manage patient medical records including diagnoses, treatments, prescriptions, and vital signs; students can review their records.
- **Notifications**: Targeted notifications, read-status tracking, and staff broadcasts to students, staff, or all users.
- **User Profiles & Audit Logs**: Profile management and audit log tracking endpoints.

## Tech Stack

- **Frontend (`frontend/`)**: React 18 (`18.3.1`), React Router DOM 6, Axios, Lucide React, `date-fns`, `styled-components`, Create React App (`react-scripts`)
- **Backend (`backend/`)**: Java 21, Spring Boot 4.0.0 (Spring Web MVC, Spring Data JPA, Spring Security), Lombok, Maven Wrapper
- **Database**: MySQL (`mysql-connector-j`)

## Repository Structure

```text
CitMedConnect-FullStack/
├── backend/       # Spring Boot 4.0 / Java 21 REST API (from ortizanomarclouis/CitMedConnect)
├── frontend/      # React 18 web client (from NicoJohnColo/Cit-MedConnect-, branch citmedconnect)
├── .gitignore
└── README.md
```

## Prerequisites

- **Java 21** (JDK 21)
- **Node.js** and **npm**
- **MySQL** running locally on port `3306`

## Running Locally

### 1. Configure MySQL & Run the Backend (`http://localhost:8080`)

Ensure MySQL is running and a database named `citmedconnect_db` is available, and verify the datasource credentials in `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/citmedconnect_db
spring.datasource.username=root
spring.datasource.password=<your-mysql-password>
```

> Hibernate is configured with `spring.jpa.hibernate.ddl-auto=update`, so tables are created/updated automatically on startup. CORS is configured to allow `http://localhost:3000` and `http://127.0.0.1:3000`.

Start the Spring Boot server from `backend/`:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

### 2. Run the Frontend (`http://localhost:3000`)

Install dependencies and start the React development server from `frontend/`:

```bash
cd frontend
npm install
npm start
```

The frontend targets `http://localhost:8080/api` by default.

## Testing & Building

### Frontend

```bash
cd frontend
npm test        # Run React test runner
npm run build   # Create production build in frontend/build/
```

### Backend

```bash
cd backend
./mvnw test     # On Windows PowerShell: .\mvnw.cmd test
```

## REST API Overview

All backend controllers are served under `/api` on port `8080`:

| Base Route | Purpose |
| --- | --- |
| `/api/users` | Registration, student/staff login, role verification, and profile endpoints |
| `/api/timeslots` | Clinic time slot management, availability lookups, and slot booking |
| `/api/appointments` | Appointment CRUD, student/staff queries, and status actions (`confirm`, `complete`, `cancel`, `reschedule`) |
| `/api/medical-records` | Patient medical records CRUD and queries by user, appointment, or date range |
| `/api/notifications` | User notifications, read-status updates, and broadcast endpoints (`students`, `staff`, `all`) |
| `/api/auditlogs` | System audit log CRUD endpoints |
