# AntGraph

AntGraph is a research project built with Spring Boot for experimenting with graph-based user relationships. It combines a Thymeleaf web interface, a MySQL-backed Spring Data JPA model, and a local graph data file used to load and add connections between users.

> **Status:** Under construction. The project is currently a prototype and is not intended for production use.

## Features

- Create and sign in to user accounts
- Store users and profile information in MySQL
- Maintain relationships as graph edges
- Traverse related users using depth-first search
- Browse simple Thymeleaf pages for login, signup, home, and friend connections

## Tech stack

- Java 17
- Spring Boot 3.0.2
- Spring Web
- Spring Data JPA / Hibernate
- Thymeleaf
- MySQL
- Maven
- HTML, CSS, and JavaScript

## Project structure

```text
src/
├── main/
│   ├── java/com/example/antgraph/
│   │   ├── AntController.java
│   │   ├── AntGraphApplication.java
│   │   ├── Antmodel.java
│   │   ├── ControlDB.java
│   │   ├── MainGraphControl.java
│   │   └── LocalDB/GraphDB_Local.txt
│   └── resources/
│       ├── application.properties
│       ├── static/
│       └── templates/
└── test/
```

## Prerequisites

- JDK 17 or newer
- Maven 3.6+ (or use the included Maven wrapper)
- A running MySQL server

## Database setup

The default database configuration is in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/sprinhdb?useSSL=false
spring.datasource.username=root
spring.datasource.password=
```

Create the configured MySQL database:

```sql
CREATE DATABASE sprinhdb;
```

For a local setup, update `spring.datasource.username` and `spring.datasource.password` if needed. Hibernate is configured with `spring.jpa.hibernate.ddl-auto=update`, so it will create or update the `AntDB` table automatically.

## Running locally

### macOS/Linux

```bash
./mvnw spring-boot:run
```

### Windows

```powershell
.\mvnw.cmd spring-boot:run
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

Alternatively, build and run the JAR:

```bash
./mvnw clean package
java -jar target/AntGraphApplication-0.0.1-SNAPSHOT.jar
```

## Main routes

| Route | Method | Purpose |
| --- | --- | --- |
| `/` | GET | Home page |
| `/login` | GET, POST | Display or submit the login form |
| `/signup` | GET, POST | Display or submit the signup form |
| `/friendadd` | GET, POST | Display the friend form or add a relationship |

## Graph storage

Graph relationships are stored in `src/main/java/com/example/antgraph/LocalDB/GraphDB_Local.txt`. Each line represents an edge as two integer graph IDs.

The current implementation uses a backslash-based file path in `MainGraphControl.java`; running outside Windows may require changing the path to a portable form, such as `src/main/java/com/example/antgraph/LocalDB/GraphDB_Local.txt`.

## Testing

Run the Spring test suite with:

```bash
./mvnw test
```

## Known limitations

- This is an early research/prototype project.
- Passwords are not hashed or securely managed.
- Empty or duplicate signup submissions need additional validation.
- Graph traversal and relationship storage contain prototype logic that may require review and refactoring.
- Database credentials and graph-file paths are currently environment-specific.
