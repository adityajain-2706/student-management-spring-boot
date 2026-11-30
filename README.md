# Student Management – Spring Boot REST API

A REST API for managing student records and the courses linked to them.

I built this project as part of my Enterprise Java lab (Experiments 1–9). It started with a basic Spring Boot endpoint and gradually grew into a MySQL-backed application with CRUD operations, JPA relationships, validation, pagination, sorting and basic authentication.

Deployment and Docker topics from Experiments 10 and 11 are not included.

## Tech stack

| Part | Used |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.1 |
| Web | Spring MVC |
| Persistence | Spring Data JPA, Hibernate |
| Database | MySQL (`studentdb`) |
| Security | Spring Security (HTTP Basic) |
| Validation | Jakarta Bean Validation |
| Build tool | Maven |

## Project structure

```text
src/main/java/com/example/ucs067/studentmanagement
├── StudentManagementApplication.java
├── Student.java
├── Course.java
├── config/
│   └── SecurityConfig.java
├── controller/
│   └── HelloController.java
├── exception/
│   └── GlobalExceptionHandler.java
└── repository/
    ├── StudentRepository.java
    └── CourseRepository.java
```

## Getting started

### Prerequisites

- JDK 21
- MySQL
- Maven (or the Maven wrapper included in the project)

### 1. Create the database

Open MySQL and run:

```sql
CREATE DATABASE studentdb;
```

### 2. Configure the database connection

Open `src/main/resources/application.properties` and set your own MySQL password:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

Do not commit your actual database password to a public repository.

The application is configured to run on port `8081`. Hibernate updates the database schema automatically using `ddl-auto=update`.

### 3. Run the application

From the project root:

```bash
./mvnw spring-boot:run
```

On Windows:

```bat
mvnw.cmd spring-boot:run
```

You can also run `StudentManagementApplication` directly from your IDE.

Once started, the API is available at:

```text
http://localhost:8081
```

## Authentication

HTTP Basic authentication is enabled.

- `GET /hello` is public.
- All other endpoints require authentication.
- The current lab configuration uses the demo credentials below, configured in `application.properties`:

```text
Username: admin
Password: admin123
```

These are development/lab credentials only. Change them before using the application outside a local learning setup, and avoid exposing real credentials in a public repository.

## API endpoints

All endpoints below are protected by HTTP Basic authentication except `GET /hello`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/hello` | Public test endpoint |
| GET | `/student` | Returns a sample student |
| GET | `/students` | Get all students |
| POST | `/students` | Add a student |
| GET | `/students/{id}` | Get a student by ID |
| PUT | `/students/{id}` | Update a student |
| DELETE | `/students/{id}` | Delete a student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search names containing a keyword |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/students/page?page=0&size=5` | Get a page of students |
| GET | `/students/sort/name` | Get students sorted by name |
| GET | `/courses` | Get all courses |
| POST | `/students/{studentId}/courses` | Add a course to a student |

### Example requests

Public endpoint:

```bash
curl http://localhost:8081/hello
```

Add a student:

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Rahul","email":"rahul@example.com"}'
```

Add a course to student with ID `1`:

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Java","credits":4}'
```

Invalid student data (blank name or invalid email) is rejected by validation:

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"name":"","email":"abc"}'
```

## Data model

**Student**

- `id`
- `name` – cannot be blank
- `email` – cannot be blank and must have a valid email format
- `courses` – list of courses associated with the student

**Course**

- `id`
- `courseName`
- `credits`
- `student` – the student the course belongs to

One student can have multiple courses. This is represented with `@OneToMany` in `Student` and `@ManyToOne` in `Course`. `@JsonManagedReference` and `@JsonBackReference` are used to prevent the related objects from serializing into an endless loop.

## Lab work covered

| Experiment | Topic | Work |
|---|---|---|
| 1–2 | Setup | Set up the tools and created the Spring Boot project |
| 3 | Basic REST API | Created the Student class and GET/POST endpoints using an in-memory `ArrayList` |
| 4 | Database | Connected MySQL and mapped `Student` as a JPA entity |
| 5 | Spring Data JPA | Added repository queries, pagination and sorting |
| 6 | Entity relationships | Added the `Course` entity and linked courses to students |
| 7 | Validation | Added `@NotBlank`, `@Email`, `@Valid` and a global exception handler |
| 8 | Testing | Tested API requests and added Spring Boot tests |
| 9 | Security | Configured HTTP Basic authentication with Spring Security |

## A few implementation details

- `StudentRepository` extends `JpaRepository<Student, Integer>`, which provides common database operations such as `findAll`, `save`, `findById` and `deleteById`.
- Methods such as `findByName`, `findByNameContaining` and `findByEmail` use Spring Data JPA's query-method naming.
- `Pageable` is used for pagination, while `Sort` is used to order student records by name.
- The `Student`–`Course` relationship uses cascading and orphan removal on the student side.
- Student request bodies are validated with Jakarta Validation. The course-creation endpoint does not currently use `@Valid`.
- `SecurityConfig` disables CSRF for this simple lab API and permits only `GET /hello` without authentication.

## Current scope

This repository reflects the work covered in the lab rather than a production-ready student information system. For example, authentication currently uses one configured demo user, and the API does not include deployment or Docker setup.

## Author

Aditya Jain  
CSE-A  
Enterprise Java Lab (UCS067)
