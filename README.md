# 🚀 RevWorkforce – Microservices HRM System

**RevWorkforce** is a cutting-edge Human Resource Management (HRM) platform designed for scalability, flexibility, and performance. Originally a monolithic application, it has been re-engineered into a modern **microservices architecture** to meet the demands of growing organizations.

---

## 🛠 Tech Stack

![Java](https://img.shields.io/badge/Java-17-black?labelColor=ED8B00&logo=java&logoColor=white) ![SpringBoot](https://img.shields.io/badge/SpringBoot-3.x-black?labelColor=6DB33F&logo=springboot&logoColor=white) ![SpringCloud](https://img.shields.io/badge/SpringCloud-Latest-black?labelColor=00758F&logo=springcloud&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-8.x-black?labelColor=4479A1&logo=mysql&logoColor=white) ![Git](https://img.shields.io/badge/Git-Manage-black?labelColor=F05032&logo=git&logoColor=white)

![Angular](https://img.shields.io/badge/Angular-19-black?labelColor=DD0031&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-5.x-black?labelColor=3178C6&logo=typescript&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.x-black?labelColor=7952B3&logo=bootstrap&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-Web-black?labelColor=E34F26&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-Style-black?labelColor=1572B6&logo=css3&logoColor=white)

![AWS](https://img.shields.io/badge/AWS-EC2%2FRDS-black?labelColor=FF9900&logo=amazon-aws&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Containers-black?labelColor=2496ED&logo=docker&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-Build-black?labelColor=C71A36&logo=apache-maven&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-black?labelColor=D24939&logo=jenkins&logoColor=white) ![Hibernate](https://img.shields.io/badge/Hibernate-ORM-black?labelColor=59666C&logo=hibernate&logoColor=white)

---

## 🏗 Microservices Architecture

The system is composed of several independent services, each with its own database, ensuring decoupled growth and maintenance.

### 🧩 Services List:
1.  **User Service**: Manages authentication (JWT), role-based access control, and user profiles.
2.  **Leave Service**: Handles leave policies, applications, balances, and approval workflows.
3.  **Performance Service**: Manages feedback, performance reviews, and goal setting.
4.  **Employee Management Service**: Core module for handling employee records and department setup.
5.  **Reporting Service**: Responsible for generating data-driven HR reports and metrics.
6.  **Notification Service**: Sends internal system alerts and updates.

### 🌐 System Infrastructure:
- **API Gateway**: A central entry point for all frontend requests, handling routing and security.
- **Eureka Server**: Facilitates dynamic service discovery across the ecosystem.
- **Config Server**: Centralized configuration management for all microservices.
- **Feign Client**: Streamlined inter-service communication for internal data fetching.
- **Resilience**: Integrated fault handling for system robustness.

```mermaid
graph TD
    UI[Angular Frontend] --> AG[API Gateway]
    AG --> ES[Eureka Server]
    AG --> CS[Config Server]
    AG --> US[User Service]
    AG --> LS[Leave Service]
    AG --> PS[Performance Service]
    AG --> EMS[Employee Service]
    AG --> RS[Reporting Service]
    AG --> NS[Notification Service]
```

---

## 👥 Role-Based Features

### 👨‍💼 Admin (System Orchestrator)
- **Employee Hub**: Onboard, edit, and manage company staff.
- **Org Structure**: Define departments, designations, and managers.
- **Policy Settings**: Configure leave types, quotas, and public holidays.
- **Insights**: Access high-level HR reports and system announcements.

### 🦸 Manager (Team Leader)
- **Team Overview**: Real-time visibility into direct reports.
- **Workflow Control**: Approve or reject leave requests with comments.
- **Talent Growth**: Provide constructive feedback on performance reviews.
- **Goal Tracking**: Monitor and guide team objectives.

### 🧑‍💻 Employee (End User)
- **Self-Service Portal**: Manage profile and view leave balances.
- **Leave Management**: Apply for leaves and track real-time status.
- **Performance**: Submit self-reviews and track personal growth goals.
- **Stay Informed**: Receive instant notifications and company announcements.

---

## 🚀 How to Run

### Prerequisites:
- Java 17+
- MySQL Server
- Maven
- Node.js & Angular CLI

### Execution Order:
1.  **Config Server**: Start first to provide configurations.
2.  **Eureka Server**: Start next for service registration.
3.  **Backend Microservices**: Boot up `User`, `Leave`, `Performance`, `Employee`, `Notification`, and `Reporting` services.
4.  **API Gateway**: Launch the gateway once services are registered.
5.  **Angular Frontend**: Run `npm install` followed by `npm start`.

---

## 📝 Future Scope
- 📧 **Automated Email Notifications** (SendGrid/AWS SES).
- 🎨 **Enhanced UI/UX** with advanced data visualizations.
- 📊 **AI-Driven Analytics** for employee performance prediction.
- 🪵 **Centralized Logging** (ELK Stack) and monitoring (Prometheus/Grafana).

---

> [!NOTE]
> This project demonstrates a robust transition from a monolith to a distributed system, highlighting expertise in Spring Cloud, microservices design patterns, and full-stack development.
