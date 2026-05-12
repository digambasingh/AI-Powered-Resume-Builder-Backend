# AI Powered Resume Builder - Backend

A scalable AI-powered Resume Builder backend developed using Spring Boot Microservices Architecture.  
This project provides authentication, resume generation, AI-powered content enhancement, job matching, notifications, feedback management, and API gateway support.

---

# 🚀 Microservices Architecture

This backend follows a microservices architecture using Spring Boot and Spring Cloud.

## Services Included

| Service | Description |
|----------|-------------|
| auth-service | User authentication & JWT security |
| resume-service | Resume CRUD operations |
| jobmatch-service | AI-based job matching |
| notification-service | Email and notification management |
| feedback-service | User feedback management |
| api-gateway | Centralized API gateway |
| eureka-service | Service discovery server |

---

# 🛠️ Tech Stack

## Backend
- Java 17
- Spring Boot
- Spring Security
- Spring Cloud Gateway
- Spring Data JPA
- Hibernate
- Maven

## Database
- MySQL
- H2 Database (for testing services)

## Security
- JWT Authentication
- BCrypt Password Encryption
- OAuth2 Google Login

## AI Integration
- Gemini API
- OpenAI API (Optional)

## Dev Tools
- Lombok
- Postman
- Git & GitHub

---

# 📁 Project Structure

```bash
AI-Resume-Builder-Backend
│
├── api-gateway
├── auth-service
├── eureka-service
├── feedback-service
├── jobmatch-service
├── notification-service
├── resume-service
│
├── pom.xml
├── README.md
└── start-backend.bat

``````
---
## Microservices Overview
---
1️⃣ Eureka Service

Service discovery server used for registering all microservices.

Run Port: 8761

2️⃣ API Gateway

Handles routing and centralized API management.

Features
Route Management
Authentication Filter
Load Balancing
Centralized Access Point
Run Port
8080

3️⃣ Auth Service

Handles:

User Registration
Login
JWT Token Generation
Google OAuth2 Login
Run Port
8081

4️⃣ Resume Service

Handles:

Resume Creation
Resume Update
Resume Deletion
Resume Templates
PDF Generation
Run Port
8082

5️⃣ Job Match Service

Provides:

AI-Based Job Recommendations
Skill Matching
Resume Analysis
Run Port
8083

6️⃣ Feedback Service

Stores and manages user feedback.

Run Port
8084

7️⃣ Notification Service

Handles:

Email Notifications
Resume Alerts
System Notifications
Run Port
8085

🔐 Authentication Flow
User registers/login using Auth Service
JWT token generated
Token validated through API Gateway
Secure APIs accessed using JWT token

🧠 AI Features
AI Resume Summary Generation
AI Skill Suggestions
ATS Optimization
Experience Enhancement
Job Matching Recommendations

🗄️ Databases
Service	Database
auth-service	MySQL
resume-service	MySQL
feedback-service	MySQL
notification-service	H2/MySQL
jobmatch-service	MySQL
⚙️ Configuration
Example application.properties
spring.application.name=auth-service

server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/resume_builder
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

jwt.secret=your_jwt_secret
jwt.expiration=86400000

▶️ Running the Project
Step 1: Start Eureka Server
cd eureka-service
mvn spring-boot:run

Step 2: Start All Microservices

Run each service individually:

cd auth-service
mvn spring-boot:run
cd resume-service
mvn spring-boot:run
cd notification-service
mvn spring-boot:run
cd feedback-service
mvn spring-boot:run
cd jobmatch-service
mvn spring-boot:run
cd api-gateway
mvn spring-boot:run

🚪 API Gateway Routes
Service	Gateway Route
Auth Service	/api/auth/**
Resume Service	/api/resume/**
Feedback Service	/api/feedback/**
Job Match Service	/api/jobmatch/**
Notification Service	/api/notification/**

📄 Important APIs
Authentication
Register
POST /api/auth/register
Login
POST /api/auth/login
Resume APIs
Create Resume
POST /api/resume/create
Get Resume
GET /api/resume/{id}
AI APIs
Generate AI Summary
POST /api/jobmatch/ai-summary
📬 Notification Features
Email Notifications
Resume Completion Alerts
Job Match Notifications
🧪 Testing

Use Postman or Swagger UI for API testing.

☁️ Deployment

Deployable on:

Render
Railway
AWS
Azure
Docker
Kubernetes
🔮 Future Enhancements
Real-Time Resume Collaboration
AI Interview Preparation
Resume Score Analysis
Multi-Language Resume Builder
Real-Time Notifications using WebSocket
👨‍💻 Developer

Developed by Digambar Singh

📄 License

This project is licensed under the MIT License.