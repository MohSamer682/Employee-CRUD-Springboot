# Employee CRUD

**A small REST API over one MySQL table, built to learn how Spring's layers fit together.**

I wrote this while working through a Spring Boot 3 course. It uses JPA's `EntityManager` directly instead of Spring Data repositories, so the work a repository normally hides is visible in the DAO.

Java 21, Spring Boot 3.5, JPA/Hibernate, MySQL.

## Endpoints

| Method | Path | Does |
|---|---|---|
| GET | `/api/employees` | List all |
| GET | `/api/employees/{id}` | Get one |
| POST | `/api/employees` | Add. Any `id` in the body is ignored |
| PUT | `/api/employees` | Replace, matched by the `id` in the body |
| PATCH | `/api/employees/{id}` | Change only the fields you send. `id` is not allowed in the body |
| DELETE | `/api/employees/{id}` | Delete |

## Run it

You need JDK 21 and MySQL.

1. Create the database and five sample rows. This drops any existing `employee` table in `employee_directory`.

   ```bash
   mysql -u root -p < spring-boot-employee-sql-script/employee-directory.sql
   ```

2. Start the app with your own MySQL login:

   ```bash
   cd Spring-boot-rest-crud-employee-list-employees
   export SPRING_DATASOURCE_USERNAME=root
   export SPRING_DATASOURCE_PASSWORD=your-password
   sh mvnw spring-boot:run
   ```

3. Try it:

   ```bash
   curl localhost:8080/api/employees
   curl -X PATCH localhost:8080/api/employees/1 \
     -H 'Content-Type: application/json' \
     -d '{"email":"leslie@example.com"}'
   ```

## How a request travels

`EmployeeRestController` → `EmployeeService` → `EmployeeDAO` → `EntityManager` → MySQL

PATCH is the interesting one. It turns the stored employee into a JSON node, merges your fields over it with `ObjectNode.setAll`, and saves the result.

## Known gaps

- A missing employee returns 500. It should be 404.
- POST returns `id: 0` instead of the new id, because the controller returns the object it received and not the saved one.
- No input validation, and the only test checks that the app starts.
