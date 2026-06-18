# Spring Boot REST API Project

A simple Spring Boot REST API project with comprehensive unit tests using JUnit 5, Mockito, and Spring Test.

## Features

- RESTful API for User management (CRUD operations)
- Spring Data JPA with H2 in-memory database
- Unit tests for Service layer (UserServiceTest)
- Integration tests for Controller layer (UserControllerTest)
- Mockito for mocking dependencies
- Lombok for reducing boilerplate code

## Project Structure

```
src/
├── main/
│   ├── java/com/example/
│   │   ├── Application.java              # Main application class
│   │   ├── model/
│   │   │   └── User.java                 # User entity
│   │   ├── repository/
│   │   │   └── UserRepository.java       # Data access layer
│   │   ├── service/
│   │   │   └── UserService.java          # Business logic
│   │   └── controller/
│   │       └── UserController.java       # REST API endpoints
│   └── resources/
│       └── application.properties        # Configuration
└── test/
    └── java/com/example/
        ├── service/
        │   └── UserServiceTest.java      # Service layer tests
        └── controller/
            └── UserControllerTest.java   # Controller layer tests
```

## Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- Spring Boot 3.1.5

## Dependencies

- Spring Boot Web Starter
- Spring Boot Data JPA
- H2 Database
- Lombok
- JUnit 5
- Mockito

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/msuguna-ui/springboot-rest-api.git
cd springboot-rest-api
```

### 2. Build the project

```bash
mvn clean install
```

### 3. Run the application

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

### 4. Run the tests

```bash
mvn test
```

## API Endpoints

### Create a new user
```bash
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "address": "123 Main St"
}
```

### Get user by ID
```bash
GET /api/users/{id}
```

### Get all users
```bash
GET /api/users
```

### Get user by email
```bash
GET /api/users/email/{email}
```

### Update user
```bash
PUT /api/users/{id}
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "0987654321",
  "address": "456 Oak Ave"
}
```

### Delete user
```bash
DELETE /api/users/{id}
```

## Testing

### Service Layer Tests (UserServiceTest)

Tests for business logic in UserService:
- Creating a user
- Retrieving users (by ID, by email, all users)
- Updating a user
- Deleting a user
- Handling not found scenarios

Uses `@ExtendWith(MockitoExtension.class)` and mocks the UserRepository.

### Controller Layer Tests (UserControllerTest)

Integration tests for REST endpoints:
- Testing HTTP status codes
- Testing JSON response structure
- Testing error scenarios

Uses `@WebMvcTest` and MockMvc for testing.

## Test Coverage

- **UserServiceTest**: 8 test methods
  - ✓ testCreateUser
  - ✓ testGetUserById
  - ✓ testGetUserByIdNotFound
  - ✓ testGetAllUsers
  - ✓ testUpdateUser
  - ✓ testUpdateUserNotFound
  - ✓ testDeleteUser
  - ✓ testDeleteUserNotFound
  - ✓ testGetUserByEmail

- **UserControllerTest**: 9 test methods
  - ✓ testCreateUser
  - ✓ testGetUserById
  - ✓ testGetUserByIdNotFound
  - ✓ testGetAllUsers
  - ✓ testUpdateUser
  - ✓ testUpdateUserNotFound
  - ✓ testDeleteUser
  - ✓ testDeleteUserNotFound
  - ✓ testGetUserByEmail

## Technologies Used

- **Spring Boot 3.1.5**: Framework for building the application
- **Spring Data JPA**: Object-relational mapping
- **H2 Database**: In-memory database for testing
- **JUnit 5**: Testing framework
- **Mockito**: Mocking framework
- **Lombok**: Reduce boilerplate code
- **Maven**: Build tool

## Author

msuguna-ui

## License

MIT
