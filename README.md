Student Management – Spring Boot REST API

A small REST API for managing students and the courses they take. I built it step by step over the Enterprise Java lab (Experiments 1–9), starting from a plain "Hello" endpoint and ending with a MySQL-backed API that has validation and basic authentication.

Experiments 10 and 11 (deployment / Docker) were not part of our syllabus, so they are not included.

Tech stack
Part	Used
Language	Java 21
Framework	Spring Boot 4.1.1
Modules	Spring MVC, Spring Data JPA, Spring Security, Bean Validation
Database	MySQL (studentdb)
Build tool	Maven (wrapper included)
IDE	IntelliJ IDEA
Project structure
src/main/java/com/example/ucs067/studentmanagement
├── StudentManagementApplication.java
├── Student.java                  # entity
├── Course.java                   # entity
├── config/SecurityConfig.java    # HTTP Basic auth rules
├── controller/HelloController.java
├── exception/GlobalExceptionHandler.java
└── repository/
├── StudentRepository.java
└── CourseRepository.java
How to run
Install Java 21 and MySQL.
Create the database:
sql
CREATE DATABASE studentdb;
Open src/main/resources/application.properties and put your own MySQL password:
properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
Start the app:
bash
./mvnw spring-boot:run

(on Windows: mvnw.cmd spring-boot:run, or just press Run in IntelliJ) 5. The server runs on http://localhost:8081. Tables are created automatically (ddl-auto=update).

Demo login for the protected endpoints (set in application.properties, only for lab use): admin / admin123

API endpoints

Everything except GET /hello needs HTTP Basic authentication.

Method	URL	What it does
GET	/hello	Public test endpoint
GET	/student	Returns one hard-coded sample student
GET	/students	All students
GET	/students/{id}	One student, 404 if not found
POST	/students	Add a student (validated)
PUT	/students/{id}	Update a student (validated)
DELETE	/students/{id}	Delete a student
GET	/students/search/name/{name}	Exact name match
GET	/students/search/name/contains/{keyword}	Name contains keyword
GET	/students/search/email/{email}	Search by email
GET	/students/page?page=0&size=5	Paginated list
GET	/students/sort/name	Sorted by name
GET	/courses	All courses
POST	/students/{studentId}/courses	Add a course to a student
Example requests
bash
# public
curl http://localhost:8081/hello

# add a student
curl -u admin:admin123 -X POST http://localhost:8081/students \
-H "Content-Type: application/json" \
-d '{"name":"Rahul","email":"rahul@example.com"}'

# add a course to student 1
curl -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
-H "Content-Type: application/json" \
-d '{"courseName":"Java","credits":4}'

# invalid data (blank name, bad email) -> rejected
curl -u admin:admin123 -X POST http://localhost:8081/students \
-H "Content-Type: application/json" \
-d '{"name":"","email":"abc"}'
Data model
Student: id, name (not blank), email (not blank, valid email), list of courses
Course: id, courseName, credits, and the student it belongs to
One student can have many courses (@OneToMany / @ManyToOne). I used @JsonManagedReference and @JsonBackReference so the JSON output does not loop forever between student and course.
What I did in each experiment
Exp	Topic	What I implemented:
1–2	Setup	Installed the tools and created the Spring Boot project
3	Basic REST API	Student class, GET and POST endpoints using an in-memory ArrayList
4	Database	Connected MySQL, turned Student into a JPA entity
5	Spring Data JPA	StudentRepository with derived queries (findByName, findByNameContaining, findByEmail), pagination and sorting
6	Relationships	Course entity, one-to-many between Student and Course, course endpoints
7	Validation	@NotBlank, @Email, @Valid, and a global exception handler
8	Testing	Testing the API with cURL and automated tests in Spring Boot
9	Security	HTTP Basic authentication with Spring Security

Key concepts and learning outcomes:
1. REST controllers: @RestController with @GetMapping, @PostMapping, @PutMapping and @DeleteMapping maps HTTP requests to Java methods, and the returned objects are converted to JSON automatically.
2. Persistence: The first version kept students in an ArrayList, so data was lost on restart. Moving to MySQL with JPA made the data permanent.
3. Spring Data JPA: StudentRepository extends JpaRepository, so findAll, save, findById and deleteById come ready-made. Methods like findByName and findByNameContaining are turned into SQL just from their names. Pageable and Sort give pagination and sorting without extra queries.
4. Relationships: @OneToMany on Student and @ManyToOne on Course create a foreign key from course to student. cascade = ALL and orphanRemoval = true mean courses are saved and deleted along with their student.
5. Validation: @NotBlank and @Email on the entity, together with @Valid in the controller, reject bad input before it reaches the database. A global exception handler keeps the error response in one place.
6. Security: Spring Security with HTTP Basic auth protects every endpoint except GET /hello. The credentials are read from application.properties.
7. Testing: The API can be checked from the command line with cURL, and there is a Spring Boot test class for automated checks.
8. Good practice: Database passwords should not be pushed to GitHub, so the repository only has a placeholder.

Notes and limitations:
1. CSRF protection is disabled in SecurityConfig to keep the lab API simple with cURL/Postman. It should be handled properly in a real application.
2. The login (admin / admin123) is a single demo user kept in application.properties. A real system would store users in the database with hashed passwords.
3. @JsonManagedReference / @JsonBackReference stop the infinite JSON loop between Student and Course.
4. The course endpoint (POST /students/{studentId}/courses) does not validate the request body yet. Only the student endpoints use @Valid.
Author

Aditya Jain