# 🏥 Hospital Patient Management System

A full-stack **Hospital Patient Management System** developed using **Spring Boot, React, and MySQL**. This application provides a centralized interface for managing patient records, appointments, dashboard statistics, and reports.

The project follows a RESTful API architecture, separating the frontend and backend for maintainability and scalability.

---

## 📌 Project Overview

The Patient Management System is designed to simplify hospital patient record management through a web-based application.

It allows administrators to register patients, manage existing records, search and filter patient information, monitor appointments, and view analytical reports through an interactive dashboard.

## ✨ Features

### 1. Dashboard
- Overview of total patients.
- Active patient statistics.
- Upcoming appointment statistics.
- New patient statistics.
- Latest registered patients.
- Quick navigation to patient management.

### 2. Patient Management
- Register new patients.
- View all patient records.
- Update patient information.
- Delete patient records.
- Search patients by name and patient ID.
- Filter patients using multiple criteria.
- Sort patient records.
- Pagination with configurable page size.

### 3. Appointment Management
- View appointment-related information.
- Monitor upcoming appointments.
- Display doctor and appointment details.

### 4. Reports & Analytics
- Total patient statistics.
- Active and other patient status counts.
- Gender distribution.
- Blood group distribution.
- Upcoming appointment statistics.
- New patient registrations within the last seven days.

### 5. Backend Features
- RESTful API development.
- DTO-based request and response handling.
- Spring Data JPA integration.
- Dynamic search and filtering.
- Pagination and sorting.
- Input validation.
- Global exception handling.
- Database integration using MySQL.
- Environment-based database configuration.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, HTML5, CSS3 |
| Frontend Tool | Vite |
| Backend | Java 21, Spring Boot 4.1.1 |
| API | REST APIs |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL 8 |
| Build Tool | Maven |
| Version Control | Git, GitHub |
| API Testing | Postman |

---

## 🏗️ Project Architecture

The application follows a three-layer architecture:

```text
             React Frontend
                   |
                   | HTTP / REST API
                   |
             Spring Boot
                   |
          -------------------
          |        |        |
       Controller Service Repository
          |        |        |
          -------------------
                   |
              Spring Data JPA
                   |
                Hibernate
                   |
                MySQL
```

### Backend Architecture

```text
patient-management/
│
├── src/main/java/com/hospital/patientmanagement/
│   │
│   ├── controller/
│   │   └── PatientController.java
│   │
│   ├── dto/
│   │   ├── PatientRequestDTO.java
│   │   ├── PatientResponseDTO.java
│   │   ├── PatientReportDTO.java
│   │   └── PatientMapper.java
│   │
│   ├── entity/
│   │   └── Patient.java
│   │
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── PatientNotFoundException.java
│   │   └── ...
│   │
│   ├── repository/
│   │   └── PatientRepository.java
│   │
│   ├── service/
│   │   └── PatientService.java
│   │
│   ├── specification/
│   │   └── PatientSpecification.java
│   │
│   └── PatientManagementApplication.java
│
├── src/main/resources/
│   └── application.properties
│
└── pom.xml
```

### Frontend Architecture

```text
patient-management-frontend/
│
├── public/
│
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Java JDK 21
- Node.js and npm
- MySQL 8
- Maven (or use the included Maven Wrapper)
- Git
- Eclipse IDE or IntelliJ IDEA
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/saivaraprasadmuvvala/Patient-Management-System.git
```

Navigate to the project directory:

```bash
cd Patient-Management-System
```

### 2. Database Configuration

Create the MySQL database:

```sql
CREATE DATABASE hospital_patient_management;
```

Configure your database connection using environment variables.

The backend `application.properties` file expects:

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Set the environment variables in PowerShell:

```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/hospital_patient_management"
$env:DB_USERNAME="your_mysql_username"
$env:DB_PASSWORD="your_mysql_password"
```

Replace the example username and password with your local MySQL credentials.

**Note:** Never commit actual database passwords or other sensitive credentials to GitHub.

### 3. Run the Backend

Navigate to the backend directory:

```bash
cd patient-management
```

Run the application using Maven Wrapper:

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Or run `PatientManagementApplication.java` directly from Eclipse.

Backend URL:

```text
http://localhost:8080
```

### 4. Run the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd patient-management-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

## 🔗 REST API Endpoints

Base URL:

```text
http://localhost:8080/api/patients
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/patients` | Register a new patient |
| GET | `/api/patients` | Retrieve patient records |
| GET | `/api/patients/{id}` | Retrieve a patient by ID |
| PUT | `/api/patients/{id}` | Update patient information |
| DELETE | `/api/patients/{id}` | Delete a patient |
| GET | `/api/patients/filter` | Search and filter patient records |
| GET | `/api/patients/reports/summary` | Retrieve patient statistics and reports |

---

## 📊 Application Modules

| Module | Responsibility |
|---|---|
| Dashboard | Patient statistics and latest records |
| Patients | Patient registration and record management |
| Appointments | Appointment-related information |
| Reports | Patient analytics and statistics |

---

## 🔒 Security and Configuration

- Database credentials are supplied through environment variables.
- Sensitive configuration values are not hardcoded into the application.
- Backend request validation helps maintain data integrity.
- Global exception handling provides structured error responses.

---

## 🚀 Future Enhancements

- User authentication and authorization using Spring Security.
- Role-based access control for administrators, doctors, and staff.
- Doctor management module.
- Advanced appointment scheduling.
- Prescription and medical history management.
- Improved reporting and data visualization.
- Deployment to a cloud platform.

---

## 👨‍💻 Developer

**Sai Vara Prasad Muvvala**

- GitHub: [@saivaraprasadmuvvala](https://github.com/saivaraprasadmuvvala)
- Project Repository: [Patient Management System](https://github.com/saivaraprasadmuvvala/Patient-Management-System)

---

## 📄 License

This project is developed for educational and learning purposes.

---

⭐ If you find this project useful, consider giving the repository a star!
