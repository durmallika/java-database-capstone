# Smart Clinic Managemenrt System


## 🏥 Smart Clinic Management System

A Java-based Smart Clinic Management System designed to simplify clinic operations, manage patient records, coordinate doctor appointments, and organize healthcare-related information using relational and NoSQL databases.

📌 Project Overview

The Smart Clinic Management System is a backend application developed using Java and Spring Boot as part of a Java Database Capstone project.

The application follows a three-tier architecture and integrates MySQL and MongoDB to manage structured and unstructured healthcare data.

MySQL handles relational information such as patients, doctors, appointments, administrators, and payments, while MongoDB supports flexible document-based information such as prescriptions, feedback, messages, and activity logs.

🚀 Key Features

The system is designed around three primary user roles:

👨‍💼 Admin
Manage patient information.
Manage doctor information and specializations.
Manage clinic locations.
Monitor appointments.
Manage administrative information.
🧑‍⚕️ Doctor
Access doctor-related information.
View and manage appointments.
Maintain prescription information.
Communicate with patients.
🧑 Patient
Maintain patient information.
Access appointment-related information.
View prescription information.
Submit feedback.
Communicate with doctors.
🛠️ Technology Stack
Technology	Purpose
Java 17	Programming language
Spring Boot 3.4.4	Backend framework
Spring Web	REST API development
Spring Data JPA	Relational database operations
Spring Data MongoDB	NoSQL database operations
MySQL	Relational database
MongoDB	Document database
Thymeleaf	Server-side UI templates
Maven	Dependency management and build
JWT	Token-based authentication support
Bean Validation	Input validation
JUnit	Application testing
🏗️ System Architecture

The application follows a three-tier architecture.

Presentation Layer
Thymeleaf templates for Admin and Doctor dashboards.
REST APIs for application modules.
Application Layer
Spring Boot controllers.
Service layer.
Business logic and validation.
Data Layer
MySQL repositories using Spring Data JPA.
MongoDB repositories using Spring Data MongoDB.
Application Flow
text
        User / Client
              |
              v
     Presentation Layer
    (Thymeleaf / REST API)
              |
              v
      Controller Layer
              |
              v
        Service Layer
              |
       +------+------+
       |             |
       v             v
  MySQL Repository  MongoDB Repository
       |             |
       v             v
     MySQL         MongoDB

🗄️ Database Design

The project uses two databases.

1. MySQL – Relational Database

MySQL stores structured clinic information.

Table	Description
patients	Patient personal information
doctors	Doctor details and specialization
appointments	Patient-doctor appointments
admin	Administrator credentials
clinic_locations	Clinic location information
payments	Patient payment records

Relationships:

Each appointment references a patient and a doctor.
Payments are associated with patients.
Primary keys and foreign keys maintain relational integrity.
2. MongoDB – NoSQL Database

MongoDB stores flexible document-based information.

Collection	Description
prescriptions	Prescriptions and medication details
feedback	Patient feedback and ratings
logs	User activity and system logs
messages	Patient-doctor communication
fileUpload	Uploaded documents and attachments

MongoDB provides flexibility for storing nested documents, arrays, and dynamically structured information.

📁 Project Structure
text
java-database-capstone/
│
├── app/
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/
│           │   └── ...
│           └── resources/
│               ├── application.properties
│               └── templates/
│
├── .github/
│   └── workflows/
│
├── schema-architecture.md
├── schema-design.md
├── user_stories.md
├── LICENSE
└── README.md

⚙️ Installation and Setup
Prerequisites

Make sure the following tools are installed:

Java Development Kit (JDK) 17 or later.
Apache Maven.
MySQL Server.
MongoDB Server or MongoDB Atlas account.
Git.
IDE such as IntelliJ IDEA, Eclipse, or VS Code.
Step 1: Clone the Repository
bash
git clone https://github.com/durmallika/java-database-capstone.git

Step 2: Navigate to the Application Directory
bash
cd java-database-capstone/app

Step 3: Configure the Databases

Create a MySQL database for the application.

sql
CREATE DATABASE smart_clinic;


Configure your MySQL and MongoDB connections in:

src/main/resources/application.properties

Example configuration:

properties
## MySQL Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/smart_clinic
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

## MongoDB Configuration
spring.data.mongodb.uri=${MONGODB_URI}


Replace the environment variables with your database credentials and connection URI.

Important: Never commit database passwords, secret keys, or other sensitive credentials to GitHub.

Step 4: Build the Application
bash
mvn clean install

Step 5: Run the Application
bash
mvn spring-boot:run


The application will use the port configured in Spring Boot (8080 by default).

🧪 Testing

Run the project's test suite using:

bash
mvn test

📚 Project Documentation

Additional project documentation:

Database Schema Design
System Architecture
User Stories
🔐 Security

The project includes JWT-related dependencies and Spring Boot validation support.

Database credentials and authentication secrets should be managed through environment variables rather than hardcoded in application files.

🎯 Learning Objectives

This capstone project demonstrates:

Java application development using Spring Boot.
Relational database design and management.
NoSQL database integration.
Database relationships and entity mapping.
REST API development.
Three-tier application architecture.
Repository and service layer patterns.
Data validation and application testing.
🔮 Future Enhancements

Potential improvements include:

Appointment scheduling and availability management.
Secure role-based access control.
Online payment integration.
Prescription management enhancements.
Patient notifications and reminders.
Reporting and analytics dashboards.
Automated integration testing.
👩‍💻 Author

Durmallika

GitHub: @durmallika

📄 License

This project is licensed under the Apache License 2.0. See the LICENSE file for details.

⭐ If you find this project useful, consider giving the repository a star!
