# 🔐 User Management API

A RESTful API for user management with JWT authentication, built with Spring Boot and PostgreSQL.

---

## 👨‍💻 Author

**Juan Sebastián Carrillo Rivera**  
📍 Ibagué, Colombia  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/sebastian-carrillo-a1007b371/)

---

## 🚀 Tech Stack

| Technology | Version |
|---|---|
| Java | 17 |
| Spring Boot | 3.4.4 |
| Spring Security | 6.4.4 |
| JWT (jjwt) | 0.11.5 |
| PostgreSQL | 18+ |
| Maven | 3.x |
| Lombok | 1.18.36 |

---

## ✨ Features

- ✅ User registration with encrypted passwords (BCrypt)
- ✅ JWT-based authentication (JSON Web Token)
- ✅ Protected endpoints — require a valid token
- ✅ User listing without exposing passwords
- ✅ Clean architecture with DTOs, Services, and Repositories

---

## 📁 Project Structure

```
src/main/java/com/jscar/usermanagement/
├── config/
│   └── SecurityConfig.java
├── controller/
│   ├── AuthController.java
│   ├── HelloController.java
│   └── UserController.java
├── dto/
│   ├── LoginRequest.java
│   ├── LoginResponse.java
│   └── UserResponse.java
├── model/
│   └── User.java
├── repository/
│   └── UserRepository.java
├── security/
│   ├── JwtAuthFilter.java
│   └── JwtService.java
└── UserManagementApplication.java
```

---

## ⚙️ Setup

### Prerequisites

- Java 17+
- PostgreSQL up and running
- Maven 3.x

### 1. Create the database

```sql
CREATE DATABASE user_management_db;
```

### 2. Environment variables

Create a `.env` file in the project root:

```
DB_URL=jdbc:postgresql://localhost:5432/user_management_db
DB_USERNAME=postgres
DB_PASSWORD=your_password
JWT_SECRET=super_secret_key_1234567890abcdef
```

### 3. Run the project

```bash
mvn spring-boot:run
```

The API will be available at `http://localhost:8080`

---

## 📬 Endpoints

### Public (no authentication required)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Check if the API is running |
| POST | `/api/users` | Register a new user |
| POST | `/auth/login` | Login and get a JWT token |

### Protected (JWT token required)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | List all users |

---

## 🧪 Usage Examples

### Register a user
```http
POST http://localhost:8080/api/users
Content-Type: application/json

{
  "name": "Juan",
  "email": "juan@email.com",
  "password": "1234"
}
```

**Response `201 Created`:**
```json
{
  "id": 1,
  "name": "Juan",
  "email": "juan@email.com"
}
```

---

### Login
```http
POST http://localhost:8080/auth/login
Content-Type: application/json

{
  "email": "juan@email.com",
  "password": "1234"
}
```

**Response `200 OK`:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

---

### List users (with token)
```http
GET http://localhost:8080/api/users
Authorization: Bearer <your_token_here>
```

**Response `200 OK`:**
```json
[
  {
    "id": 1,
    "name": "Juan",
    "email": "juan@email.com"
  }
]
```

---

## 🔒 Security

- Passwords are stored encrypted with **BCrypt**
- Authentication uses **JWT** with a 1-hour expiration
- Sensitive data is managed through **environment variables**
- The `password` field is never exposed in API responses

---

## 📄 License

This project is for educational and personal use.
