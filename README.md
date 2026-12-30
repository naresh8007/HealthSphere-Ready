# HealthSphere – Smart Healthcare Management System

A full-stack healthcare management application designed to simplify hospital operations, improve patient management, and streamline communication between patients, doctors, and hospital staff.

## Overview

**HealthSphere** is a web-based Hospital Management System built using React, Spring Boot, MySQL, and ASP.NET Core. It provides role-based access to different hospital users and supports essential healthcare workflows such as appointment scheduling, patient records, prescriptions, laboratory reports, billing, and notifications.

The application follows a layered backend architecture and uses JWT-based authentication to secure access to its features.

## Key Features

- **Role-Based Access Control:** Separate access and dashboards for Admin, Doctor, Patient, Receptionist, and Lab Technician.
- **Secure Authentication:** JWT-based authentication and authorization.
- **Appointment Management:** Schedule and manage patient appointments.
- **Patient Management:** Maintain patient information and medical records.
- **Medical Records:** Manage prescriptions and laboratory reports.
- **Billing Management:** Handle invoices, billing, and insurance-related information.
- **Symptom Triage:** Rule-based symptom assessment to help categorize reported symptoms by severity.
- **PDF Invoice Generation:** Generate downloadable invoices.
- **API Documentation:** Swagger/OpenAPI integration for exploring backend APIs.
- **Notification Service:** ASP.NET Core-based service supporting email and SMS notifications.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Tailwind CSS, Bootstrap |
| Backend | Java, Spring Boot |
| Database | MySQL |
| Authentication | Spring Security, JWT |
| Additional Service | ASP.NET Core 8, C# |
| API Documentation | Swagger / OpenAPI |
| Communication | SMTP, Twilio |
| Build Tools | Maven, npm |

## Application Architecture

The application uses a layered architecture to separate frontend, business logic, data access, and database operations.

```text
             React Frontend
                   |
                   | REST API
                   |
             Spring Boot
                   |
          -------------------
          |        |        |
       Controller Service Repository
                            |
                          MySQL

       ASP.NET Core Notification Service
                   |
             Email / SMS
```

### Backend Request Flow

1. The user interacts with the React frontend.
2. The frontend sends HTTP requests to Spring Boot REST APIs.
3. Controllers receive and process incoming requests.
4. Service classes handle business logic.
5. Repository classes communicate with the MySQL database.
6. Responses are returned to the frontend.

## Project Modules

| Module | Description |
|---|---|
| Authentication | User login, registration, and JWT security |
| Admin | Hospital administration and user management |
| Doctor | Appointment and patient-related operations |
| Patient | Patient information and healthcare services |
| Receptionist | Appointment and administrative workflows |
| Laboratory | Laboratory reports and related operations |
| Billing | Invoice and billing management |
| Symptom Triage | Rule-based symptom severity assessment |
| Notifications | Email and SMS communication |

## Project Structure

```text
HealthSphere/
│
├── shms-frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── shms-backend/
│   ├── src/
│   ├── pom.xml
│   └── ...
│
└── SHMS/
    └── ASP.NET Core Notification Service
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js and npm
- Java 21
- Maven
- MySQL 8
- .NET 8 SDK

### 1. Clone the Repository

```bash
git clone https://github.com/naresh8007/HealthSphere-Ready.git
cd HealthSphere-Ready
```

### 2. Configure the Database

1. Start your MySQL server.
2. Create the database required by the backend.
3. Update the database connection settings in the backend configuration.
4. Configure the required database username and password.

Do not commit database passwords, JWT secrets, or API credentials to GitHub.

### 3. Run the Backend

Navigate to the backend directory:

```bash
cd shms-backend
```

Start the Spring Boot application:

```bash
mvn spring-boot:run
```

### 4. Run the Frontend

Open another terminal:

```bash
cd shms-frontend
npm install
npm start
```

The React application will typically run at:

`http://localhost:3000`

### 5. Run the Notification Service

Navigate to the notification service directory:

```bash
cd SHMS
```

Restore dependencies and run:

```bash
dotnet restore
dotnet run
```

Configure the required SMTP and Twilio settings before using notification functionality.

## Security

- JWT-based authentication.
- Spring Security integration.
- Role-based authorization.
- Protected application functionality.
- External service credentials should be configured securely.

## Learning Outcomes

This project demonstrates practical implementation of:

- Full-stack web application development.
- REST API development using Spring Boot.
- Frontend and backend integration using React.
- Relational database integration using MySQL.
- Authentication and authorization using JWT.
- Layered software architecture.
- Integration of an ASP.NET Core service with external communication providers.
- API documentation using Swagger.

## Future Enhancements

- Real-time notifications.
- Online appointment booking improvements.
- Enhanced analytics and reporting.
- Integration with additional healthcare services.
- Improved automated testing and deployment workflows.


*HealthSphere is an academic full-stack project developed to demonstrate healthcare workflow management and modern software development technologies.*
