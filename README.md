# Student Management REST API Using Spring Boot

## Run
Requires Java 17+ and Maven.

    mvn spring-boot:run

Base URL: `http://localhost:8080`

## Endpoints
| Method | Endpoint | Description | Success | Errors |
|---|---|---|---|---|
| POST | /api/students | Add a student | 201 | 400, 409 |
| GET | /api/students | Get all students | 200 | |
| GET | /api/students/{id} | Get student by ID | 200 | 404 |
| PUT | /api/students/{id} | Update student | 200 | 400, 404 |
| DELETE | /api/students/{id} | Delete student | 204 | 404 |

## Sample JSON
    {
      "id": 101,
      "name": "Rahim Ahmed",
      "email": "rahim@gmail.com",
      "department": "CSE",
      "semester": "5th"
    }
