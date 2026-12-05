# CitMedConnect Full-Stack

Combined full-stack repository containing both the React frontend and Spring Boot backend with full Git commit histories preserved.

## Structure
- `frontend/` — React 18 web client (originally from `https://github.com/NicoJohnColo/Cit-MedConnect-.git`, branch `citmedconnect`)
- `backend/` — Spring Boot 4.0 / Java 21 REST API backed by MySQL (originally from `https://github.com/ortizanomarclouis/CitMedConnect.git`, `CitMedConnect/` subtree on `main`)

## Running Locally

### 1. Backend (`http://localhost:8080`)
Ensure MySQL is running with database `citmedconnect_db` configured in `backend/src/main/resources/application.properties`, then:
```bash
cd backend
./mvnw spring-boot:run
```
*(On Windows PowerShell, use `.\mvnw.cmd spring-boot:run`.)*

### 2. Frontend (`http://localhost:3000`)
```bash
cd frontend
npm install
npm start
```
