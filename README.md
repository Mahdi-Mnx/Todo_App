# Todo Application

This is a simple Todo application built using Java Spring Boot and Thymeleaf.

## Features

- Create new todos
- Update existing todos
- Delete todos
- Search todos by title or ID
- Display all todos

## Technologies Used

- Java
- Spring Boot
- Thymeleaf
- JPA
- Tailwind (for styling)
- PostgreSQL

## Prerequisites

- Java 17 or higher
- Maven
- PostgreSQL

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Mahdi-Mnx/Todo_App.git
cd Todo_App
```

### Configure PostgreSQL

Create a local PostgreSQL database and a database user with permission to create tables. Set the connection details using Spring Boot environment variables rather than committing local credentials:

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/todo
export SPRING_DATASOURCE_USERNAME=todo_user
export SPRING_DATASOURCE_PASSWORD='your-local-password'
```

On Windows PowerShell, use `$env:VARIABLE_NAME = 'value'` instead of `export`.

### Run the application

```bash
mvn spring-boot:run
```

Open http://localhost:5000 in your browser. The application is configured to update its database schema on startup.

### Build and test

```bash
mvn test
mvn clean package
```

Keep PostgreSQL available when running tests that initialize the application context. The default build uses Java 17 and Spring Boot 3.3.1.

These settings are intended for local development; review database migrations, SQL logging and credential management before deploying.
