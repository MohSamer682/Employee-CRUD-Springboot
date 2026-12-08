# Employee CRUD (Spring Boot)

A small REST API over one MySQL table of employees. Practice project for the usual Spring layering: controller, service, DAO on JPA's `EntityManager`.

Spring Boot 3.5, Java 21, MySQL.

## Endpoints

| Method | Path | Does |
|---|---|---|
| GET | `/api/employees` | List all |
| GET | `/api/employees/{id}` | One employee |
| POST | `/api/employees` | Add (any `id` in the body is ignored) |
| PUT | `/api/employees` | Replace, matched by `id` in the body |
| PATCH | `/api/employees/{id}` | Partial update; the body may not contain `id` |
| DELETE | `/api/employees/{id}` | Delete |

The PATCH merges the request fields into the stored employee with Jackson's `ObjectNode.setAll`, so only the fields you send change.

## Run

1. Create the database and sample rows:

   ```bash
   mysql -u root -p < spring-boot-employee-sql-script/employee-directory.sql
   ```

2. Set your MySQL user and password in `Spring-boot-rest-crud-employee-list-employees/src/main/resources/application.properties`.

3. Start it:

   ```bash
   cd Spring-boot-rest-crud-employee-list-employees
   ./mvnw spring-boot:run
   ```

```bash
curl localhost:8080/api/employees
curl -X PATCH localhost:8080/api/employees/1 -H 'Content-Type: application/json' -d '{"email":"leslie@example.com"}'
```

## Layout

```
Spring-boot-rest-crud-employee-list-employees/
  src/main/java/.../cruddemo/
    rest/EmployeeRestController.java
    service/EmployeeService(Impl).java
    dao/EmployeeDAO(JpaImpl).java
    entity/Employee.java
spring-boot-employee-sql-script/
  employee-directory.sql
```
