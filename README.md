# Student Management System

A beginner-friendly REST API project built with Java 21, Spring Boot, Spring Data JPA and MySQL.

## Features
- Add a student
- View all students
- View a student by ID
- Update student details
- Delete a student
- Basic input validation and duplicate-email check

## Technologies
- Java 21
- Spring Boot 3.5.7
- Spring Web
- Spring Data JPA / Hibernate
- MySQL
- Maven
- Postman (API testing)

## Project structure

```text
src/main/java/com/example/studentmanagement/
├── StudentManagementApplication.java
├── controller/
│   └── StudentController.java
├── entity/
│   └── Student.java
├── repository/
│   └── StudentRepository.java
└── service/
    └── StudentService.java

src/main/resources/
└── application.properties
```

## Run the project

1. Install JDK 21, Maven and MySQL.
2. Create the database in MySQL:

   ```sql
   CREATE DATABASE student_db;
   ```

3. Open `src/main/resources/application.properties`.
4. Replace `your_mysql_password` with your MySQL password, or set the environment variables `DB_USERNAME` and `DB_PASSWORD`.
5. Run `StudentManagementApplication.java` from your IDE, or run:

   ```bash
   mvn spring-boot:run
   ```

Spring Boot creates the `students` table automatically because `spring.jpa.hibernate.ddl-auto=update` is configured.

## REST API endpoints

Base URL: `http://localhost:8080/api/students`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/students` | Add a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get a student by ID |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

### Example JSON body

Use this body for POST and PUT requests in Postman:

```json
{
  "name": "Arun Kumar",
  "email": "arun@example.com",
  "age": 21,
  "course": "Computer Science"
}
```

### Postman examples

- Add: `POST http://localhost:8080/api/students`
- View all: `GET http://localhost:8080/api/students`
- View one: `GET http://localhost:8080/api/students/1`
- Update: `PUT http://localhost:8080/api/students/1`
- Delete: `DELETE http://localhost:8080/api/students/1`

For POST and PUT, choose **Body → raw → JSON** in Postman.

## Notes
- This is a learning project and does not include authentication or authorization.
- Do not commit real database passwords to a public GitHub repository. Use environment variables for credentials.
