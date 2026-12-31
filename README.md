# Minor-prjt

# College Campus Grievance & Maintenance Management System

A web-based application for managing student complaints and campus
maintenance requests. The system provides separate access for students,
staff, and administrators, with complaint assignment, status updates,
dashboards, and analytics.

## Project Structure

``` text
CollegeGrievanceSystem/
├── frontend/                 # React + Vite user interface
│   ├── src/
│   │   ├── App.jsx
│   │   ├── AdminAnalytics.jsx
│   │   ├── styles.css
│   │   └── admin-analytics.css
│   └── package.json
└── grievance/                # Spring Boot REST API
    ├── src/main/java/com/college/grievance/
    │   ├── config/            # Security, JWT filter, data initializer
    │   ├── controller/        # REST API controllers
    │   ├── dto/               # Request and response objects
    │   ├── entity/            # JPA entities
    │   ├── repository/        # Database repositories
    │   └── service/           # Business logic
    ├── src/main/resources/
    │   └── application.properties
    └── pom.xml
```

## Technology Stack

### Frontend

-   React
-   Vite
-   JavaScript
-   Axios
-   Lucide React icons
-   CSS

### Backend

-   Java
-   Spring Boot
-   Spring Web MVC
-   Spring Data JPA
-   Spring Security
-   JSON Web Token (JWT)
-   Bean Validation
-   Maven

### Database

-   MySQL

## Main Modules

### 1. Student Module

-   Register and log in.
-   Submit campus complaints.
-   View complaints submitted by the logged-in student.
-   View complaint information and status.

### 2. Staff Module

-   Access the staff dashboard.
-   View assigned complaints.
-   Update the status of assigned complaints.
-   Add a status update note where supported by the API.

### 3. Admin Module

-   Access administrative dashboard statistics and analytics.
-   View and manage complaint records.
-   Assign complaints to staff members.
-   View assignment records.
-   Manage department records.
-   Access user records and administrative information.

### 4. Complaint Management

Complaints are stored and managed through REST APIs. The backend
supports student complaint submission, retrieval, status-based retrieval
for administrators, complaint details, and administrator deletion.

### 5. Staff Assignment

Administrators can assign a complaint to a staff member and retrieve
assignment information.

### 6. Complaint Status Tracking

Staff can update complaint status. Status history is stored through the
complaint status log functionality.

## Getting Started

### Prerequisites

Install the following before running the project:

-   JDK compatible with the Java version configured in
    `grievance/pom.xml` (Java 17 is configured).
-   Maven, or use the included Maven wrapper.
-   MySQL Server.
-   Node.js and npm.

### 1. Create the MySQL database

Open MySQL Workbench or the MySQL command line and run:

``` sql
CREATE DATABASE college_grievance;
```

### 2. Configure the backend database connection

Open:

`grievance/src/main/resources/application.properties`

Configure the datasource for your local MySQL installation:

``` properties
spring.application.name=grievance
spring.datasource.url=jdbc:mysql://localhost:3306/college_grievance
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8081
```

Replace the username and password with your own local MySQL credentials.
Do not commit real database passwords or JWT secrets to a public
repository. For a deployed application, use environment variables or a
secrets manager.

### 3. Run the Spring Boot backend

Open a terminal in the `grievance` directory:

``` bash
cd grievance
```

On Windows:

``` bat
mvnw.cmd spring-boot:run
```

If Maven is installed globally:

``` bash
mvn spring-boot:run
```

The backend is configured to run at:

`http://localhost:8081`

### 4. Run the React frontend

Open another terminal in the `frontend` directory:

``` bash
cd frontend
npm install
npm run dev
```

Vite displays the local frontend URL in the terminal (commonly
`http://localhost:5173`). Open that URL in your browser.

To create a production frontend build:

``` bash
npm run build
```

## API Overview

The backend uses the `/api` prefix. The following routes are defined in
the project controllers.

  --------------------------------------------------------------------------------------------------------------
  Area              Method            Endpoint                                                 Purpose
  ----------------- ----------------- -------------------------------------------------------- -----------------
  Authentication    POST              `/api/auth/register`                                     Register a user

  Authentication    POST              `/api/auth/register-staff`                               Register staff
                                                                                               (admin access)

  Authentication    POST              `/api/auth/login`                                        Log in

  Complaints        POST              `/api/complaints`                                        Submit a
                                                                                               complaint
                                                                                               (student)

  Complaints        GET               `/api/complaints/my`                                     Get logged-in
                                                                                               student's
                                                                                               complaints

  Complaints        GET               `/api/complaints`                                        Get complaints
                                                                                               (admin)

  Complaints        GET               `/api/complaints/student/{studentId}`                    Get complaints by
                                                                                               student (admin)

  Complaints        GET               `/api/complaints/status/{status}`                        Get complaints by
                                                                                               status (admin)

  Complaints        GET               `/api/complaints/{id}`                                   Get complaint
                                                                                               details (admin)

  Complaints        DELETE            `/api/complaints/{id}`                                   Delete a
                                                                                               complaint (admin)

  Assignments       POST              `/api/assignments/{complaintId}/staff/{staffId}`         Assign complaint
                                                                                               to staff (admin)

  Assignments       GET               `/api/assignments`                                       Get assignments
                                                                                               (admin)

  Assignments       GET               `/api/assignments/staff/{staffId}`                       Get assignments
                                                                                               by staff (admin)

  Assignments       GET               `/api/assignments/complaint/{complaintId}`               Get assignment by
                                                                                               complaint (admin)

  Departments       POST              `/api/departments`                                       Create department

  Departments       GET               `/api/departments`                                       List departments

  Departments       GET               `/api/departments/{id}`                                  Get department

  Departments       DELETE            `/api/departments/{id}`                                  Delete department

  Student dashboard GET               `/api/student/dashboard/statistics`                      Student dashboard
                                                                                               statistics

  Staff dashboard   GET               `/api/staff/dashboard/statistics`                        Staff dashboard
                                                                                               statistics

  Staff dashboard   GET               `/api/staff/dashboard/complaints`                        Staff complaint
                                                                                               list

  Staff dashboard   PUT               `/api/staff/dashboard/complaints/{complaintId}/status`   Update complaint
                                                                                               status

  Admin dashboard   GET               `/api/admin/dashboard/statistics`                        Admin dashboard
                                                                                               statistics

  Admin dashboard   GET               `/api/admin/dashboard/analytics`                         Admin analytics

  Complaint status  PUT               `/api/complaint-status/{complaintId}`                    Update complaint
                                                                                               status (staff)

  Complaint status  GET               `/api/complaint-status/{complaintId}`                    Get complaint
                                                                                               status history
  --------------------------------------------------------------------------------------------------------------

Some endpoints require authentication and a particular role. The backend
security configuration is the authority for access permissions. Send the
JWT access token in the `Authorization` header for protected requests:

``` http
Authorization: Bearer YOUR_JWT_TOKEN
```

## Security

-   Spring Security protects backend endpoints.
-   JWT is used for token-based authentication.
-   Role-based authorization is applied to protected operations,
    including student, staff, and administrator actions.
-   Password handling and authentication logic are implemented in the
    backend authentication services.

## Testing

You can test the REST API using Postman:

1.  Start MySQL and confirm the database connection.
2.  Start the Spring Boot backend.
3.  Register or use an account configured for your environment.
4.  Log in and obtain the JWT token.
5.  Add the token as a Bearer token for protected endpoints.
6.  Test complaint submission, assignment, status updates, and dashboard
    endpoints according to the user's role.

## Troubleshooting

-   **Database connection error:** Check that MySQL is running, the
    database exists, and the credentials in `application.properties` are
    correct.
-   **Port 8081 already in use:** Stop the other process using the port
    or change `server.port`.
-   **Frontend dependency error:** Run `npm install` inside the
    `frontend` directory.
-   **401 Unauthorized:** Log in again and provide a valid JWT token.
-   **403 Forbidden:** Confirm that the logged-in account has the role
    required by the endpoint.
-   **Frontend cannot reach backend:** Confirm that the backend is
    running and check the API base URL and CORS configuration used by
    the frontend/backend.

## Notes

-   The backend Maven project is inside the `grievance` folder, not the
    repository root.
-   The frontend is inside the `frontend` folder.
-   Database schema updates are configured with
    `spring.jpa.hibernate.ddl-auto=update`. For production, use
    controlled database migrations and review schema changes.
-   Configure credentials and secrets securely before publishing or
    deploying the project.

## License

Add the license and ownership details applicable to your project before
publishing it publicly.

## Screenshots

Add the screenshots of the demo of the project.
