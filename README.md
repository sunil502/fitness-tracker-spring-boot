# 🏋️ Fitness Tracker Backend

A secure and scalable **Fitness Tracking REST API** built using Java and Spring Boot. This project provides user authentication, fitness activity management, and recommendation management with JWT-based security.

## 🚀 Features

- User Registration and Login
- JWT-based Authentication
- Spring Security Integration
- Fitness Activity Management
- Recommendation Management
- MySQL Database Integration
- Spring Data JPA and Hibernate
- Global Exception Handling
- Request Validation
- Swagger API Documentation
- Docker Support

## 🛠️ Tech Stack

| Technology | Description |
|---|---|
| Java 25 | Programming Language |
| Spring Boot 4 | Backend Framework |
| Spring Security | Authentication & Authorization |
| JWT | Token-based Authentication |
| Spring Data JPA | Database Operations |
| Hibernate | ORM Framework |
| MySQL | Relational Database |
| Maven | Build Tool |
| Docker | Containerization |
| Swagger / OpenAPI | API Documentation |
| Lombok | Boilerplate Code Reduction |

## 📂 Project Structure

```text
fitness-tracker-spring-boot/
│
├── src/
│   ├── main/
│   │   ├── java/com/project/fitness/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── exceptions/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── security/
│   │   │   └── service/
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── Dockerfile
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/fitness-tracker-spring-boot.git
```

### 2. Navigate to Project Directory

```bash
cd fitness-tracker-spring-boot
```

### 3. Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE fitness_db;
```

### 4. Configure Environment Variables

Set the following environment variables:

```env
DB_URL=jdbc:mysql://localhost:3306/fitness_db
DB_USER=your_mysql_username
DB_PWD=your_mysql_password
JWT_SECRET=your_base64_encoded_256_bit_secret
```

**Note:** Never expose your actual database credentials or JWT secret in the repository.

### 5. Run the Application

For Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

For Linux/macOS:

```bash
./mvnw spring-boot:run
```

Application will start at:

```text
http://localhost:8080
```

## 📖 API Documentation

Swagger UI:

```text
http://localhost:8080/swagger-ui/index.html
```

Explore and test the available REST API endpoints through Swagger UI.

## 🔐 Security

- JWT token-based authentication.
- Secure API endpoints using Spring Security.
- Environment-based JWT secret configuration.
- Password-based user authentication.

## 🐳 Docker Support

Build the application:

```bash
./mvnw clean package -DskipTests
```

Build Docker image:

```bash
docker build -t fitness-tracker-backend .
```

Run Docker container:

```bash
docker run -p 8080:8080 fitness-tracker-backend
```

Make sure database connectivity and required environment variables are configured.

## 🎯 Project Objective

The objective of this project is to develop a secure backend application for fitness tracking while implementing real-world backend development concepts, including RESTful APIs, JWT authentication, database management, exception handling, and Docker containerization.

## 👨‍💻 Author

**Sunil Maurya**

- GitHub: [sunil502](https://github.com/sunil502)
- LinkedIn: [Sunil Maurya](https://linkedin.com/in/sunil-maurya-41b2bb341)

---

⭐ If you find this project useful, don't forget to give it a star!
