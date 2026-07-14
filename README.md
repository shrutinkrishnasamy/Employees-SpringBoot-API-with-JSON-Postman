# Employees Spring Boot API with JSON & Postman

A simple RESTful Employee Management API built using **Spring Boot** that performs CRUD (Create, Read, Update, Delete) operations. The API accepts and returns **JSON** data and can be tested using **Postman**.

---

## 🚀 Features

- Create Employee
- Get All Employees
- Get Employee by ID
- Update Employee Details
- Delete Employee
- RESTful API
- JSON Request & Response
- Tested using Postman
- Layered Architecture (Controller, Service, Repository)

---

## 🛠️ Technologies Used

- Java 17+
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman
- Eclipse / IntelliJ IDEA

---

## 📂 Project Structure

```
src
├── main
│   ├── java
│   │   └── com.example.demo
│   │       ├── controller
│   │       ├── service
│   │       ├── repository
│   │       ├── entity
│   │       └── DemoApplication.java
│   │
│   └── resources
│       └── application.properties
```

---

## ⚙️ Prerequisites

- Java 17 or later
- Maven
- MySQL
- Postman
- IDE (Eclipse / IntelliJ)

---

## 🔧 Database Configuration

Configure your `application.properties`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

---

## ▶️ Run the Project

Clone the repository

```bash
git clone https://github.com/shrutinkrishnasamy/Employees-SpringBoot-API-with-JSON-Postman.git
```

Navigate to the project

```bash
cd Employees-SpringBoot-API-with-JSON-Postman
```

Run the application

```bash
mvn spring-boot:run
```

Or run the main class from your IDE.

Application starts at

```
http://localhost:8080
```

---

# 📌 REST API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/employees` | Get all employees |
| GET | `/employees/{id}` | Get employee by ID |
| POST | `/employees` | Create employee |
| PUT | `/employees/{id}` | Update employee |
| DELETE | `/employees/{id}` | Delete employee |

---

## 📥 Sample JSON Request

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "department": "IT",
  "salary": 55000
}
```

---

## 📤 Sample JSON Response

```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "department": "IT",
  "salary": 55000
}
```

---

## 🧪 Testing with Postman

Import the provided Postman Collection (if included) or create requests manually.

Example:

### Create Employee

```
POST http://localhost:8080/employees
```

Body → Raw → JSON

```json
{
  "name":"John Doe",
  "email":"john@example.com",
  "department":"IT",
  "salary":55000
}
```

---

## 📷 API Testing

The API has been successfully tested using **Postman** for all CRUD operations.

- GET
- POST
- PUT
- DELETE

---

## 📖 Learning Outcomes

This project demonstrates:

- Spring Boot REST APIs
- CRUD Operations
- RequestBody
- PathVariable
- ResponseEntity
- JSON Serialization
- Dependency Injection
- Layered Architecture
- MySQL Integration
- Postman API Testing

---

## 👨‍💻 Author

**Shrutin Krishnasamy**

GitHub: https://github.com/shrutinkrishnasamy

---

## ⭐ If you found this project useful

Give the repository a ⭐ on GitHub.
