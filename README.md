# 🏏 Player Management REST API

### Spring Boot • JdbcTemplate • H2 Database • REST API

A backend **Player Management REST API** built with **Spring Boot**, **Spring JdbcTemplate**, and **H2 Database**.

The application provides complete **CRUD operations** for managing player information and demonstrates how to connect a Spring Boot application to a relational database using **JdbcTemplate and SQL queries**, without using Spring Data JPA.

---

## 📌 Project Overview

This project was created to understand how database-driven REST APIs work using the **Spring JDBC approach**.

Instead of relying on JPA/Hibernate, the application uses:

* **JdbcTemplate** for executing SQL queries
* **H2 Database** for storing player data
* **RowMapper** for converting database rows into Java objects
* **REST Controllers** for exposing API endpoints
* **Service Layer** for handling application and database logic
* **Repository Interface** for defining player operations

---

## ✨ Features

* 🔹 Create a new player
* 🔹 Retrieve all players
* 🔹 Retrieve a player using ID
* 🔹 Update player information
* 🔹 Delete a player
* 🔹 H2 database integration
* 🔹 JDBC-based database operations
* 🔹 Custom `RowMapper`
* 🔹 RESTful API architecture
* 🔹 Exception handling
* 🔹 Maven-based project

---

## 🛠️ Tech Stack

| Technology         | Usage                         |
| ------------------ | ----------------------------- |
| ☕ Java             | Programming Language          |
| 🌱 Spring Boot     | Backend Framework             |
| 🌐 Spring Web      | REST API                      |
| 🔗 Spring JDBC     | Database Connectivity         |
| ⚡ JdbcTemplate     | SQL Execution                 |
| 🗄️ H2 Database    | Relational Database           |
| 📦 Maven           | Build & Dependency Management |
| 🧪 JUnit / Mockito | Testing                       |

---

## 🏗️ Application Architecture

```text
                    Client
                      │
                      ▼
              ┌───────────────┐
              │   Controller  │
              │ PlayerController
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │    Service    │
              │ PlayerH2Service
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ JdbcTemplate  │
              └───────┬───────┘
                      │
                  SQL Queries
                      │
                      ▼
              ┌───────────────┐
              │ H2 Database   │
              │     TEAM      │
              └───────────────┘
```

### Request Flow

```text
HTTP Request
     ↓
Controller
     ↓
Service
     ↓
JdbcTemplate
     ↓
SQL Query
     ↓
H2 Database
     ↓
PlayerRowMapper
     ↓
Java Player Object
     ↓
HTTP Response
```

---

## 📂 Project Structure

```text
springboot-player-management-jdbc-h2/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/player/
│       │       │
│       │       ├── controller/
│       │       │   └── PlayerController.java
│       │       │
│       │       ├── model/
│       │       │   ├── Player.java
│       │       │   └── PlayerRowMapper.java
│       │       │
│       │       ├── repository/
│       │       │   └── PlayerRepository.java
│       │       │
│       │       ├── service/
│       │       │   └── PlayerH2Service.java
│       │       │
│       │       └── PlayerApplication.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

---

## 🗄️ Database

The application uses **H2 Database** to store player information.

### `TEAM` Table

```text
TEAM
│
├── playerId
├── playerName
├── jerseyNumber
└── role
```

### Example Data

| Player ID | Player Name    | Jersey Number | Role    |
| --------: | -------------- | ------------: | ------- |
|         1 | Virat Kohli    |            18 | Batsman |
|         2 | Rohit Sharma   |            45 | Batsman |
|         3 | Jasprit Bumrah |            93 | Bowler  |

---

# 🔗 REST API Endpoints

## 1️⃣ Get All Players

```http
GET /players
```

Returns all players stored in the database.

### Example Response

```json
[
  {
    "playerId": 1,
    "playerName": "Virat Kohli",
    "jerseyNumber": 18,
    "role": "Batsman"
  }
]
```

---

## 2️⃣ Get Player by ID

```http
GET /players/{playerId}
```

### Example

```http
GET /players/1
```

Returns the player with the specified ID.

If the player does not exist:

```text
404 NOT FOUND
```

---

## 3️⃣ Add Player

```http
POST /players
```

### Request Body

```json
{
  "playerName": "Rohit Sharma",
  "jerseyNumber": 45,
  "role": "Batsman"
}
```

Creates a new player in the H2 database.

---

## 4️⃣ Update Player

```http
PUT /players/{playerId}
```

### Example

```http
PUT /players/1
```

### Request Body

```json
{
  "playerName": "Virat Kohli",
  "jerseyNumber": 18,
  "role": "Batsman"
}
```

Updates the specified player's information.

---

## 5️⃣ Delete Player

```http
DELETE /players/{playerId}
```

### Example

```http
DELETE /players/1
```

Deletes the player from the database.

---

# ⚡ JdbcTemplate

The main purpose of this project is to demonstrate **database operations using Spring JdbcTemplate**.

### SELECT

```java
db.query(
    "select * from team",
    new PlayerRowMapper()
);
```

### SELECT by ID

```java
db.queryForObject(
    "select * from team where playerId = ?",
    new PlayerRowMapper(),
    playerId
);
```

### INSERT

```java
db.update(
    "insert into team(playerName, jerseyNumber, role) values (?,?,?)",
    player.getPlayerName(),
    player.getJerseyNumber(),
    player.getRole()
);
```

### UPDATE

```java
db.update(
    "update team set playerName = ? where playerId = ?",
    player.getPlayerName(),
    playerId
);
```

### DELETE

```java
db.update(
    "delete from team where playerId = ?",
    playerId
);
```

---

# 🔄 PlayerRowMapper

The `PlayerRowMapper` is responsible for converting a database row into a Java `Player` object.

```text
H2 Database Row
       ↓
 PlayerRowMapper
       ↓
 Player Object
```

This allows database results returned by `JdbcTemplate` to be represented as Java objects.

---

# 🖥️ H2 Console

The project uses the H2 database console for inspecting and working with the database.

After starting the application, open:

```text
http://localhost:8080/h2-console
```

Use the JDBC URL configured in:

```text
src/main/resources/application.properties
```

The H2 console allows you to:

* View database tables
* Execute SQL queries
* Inspect player records
* Verify INSERT, UPDATE and DELETE operations

---

# ▶️ Getting Started

## Prerequisites

Make sure you have installed:

* Java 8+
* Maven
* Git

---

## 1. Clone the Repository

```bash
git clone https://github.com/K-Sandeep07/springboot-player-management-jdbc-h2.git
```

---

## 2. Open the Project

```bash
cd springboot-player-management-jdbc-h2
```

---

## 3. Build the Application

```bash
mvn clean install
```

---

## 4. Run the Application

```bash
mvn spring-boot:run
```

The application will start at:

```text
http://localhost:8080
```

---

# 🧪 API Testing

The API can be tested using:

* **Postman**
* **cURL**
* Browser for GET requests
* H2 Console for database verification

### Example cURL Request

```bash
curl http://localhost:8080/players
```

For POST, PUT and DELETE operations, Postman can be used to send HTTP requests with JSON request bodies.

---

# 🎯 What I Learned

Through this project, I practiced:

* Building REST APIs with Spring Boot
* Implementing CRUD operations
* Connecting Spring Boot with H2
* Using `JdbcTemplate`
* Writing SQL queries inside a Spring application
* Implementing `RowMapper`
* Dependency Injection
* Layered architecture
* Handling HTTP exceptions
* Working with Maven
* Testing REST APIs using Postman

---

# 🔮 Future Improvements

Possible improvements for this project include:

* 🔐 Spring Security & JWT authentication
* 📚 Swagger / OpenAPI documentation
* ✅ Bean Validation
* ⚠️ Global exception handling with `@ControllerAdvice`
* 🔍 Player search functionality
* 📄 Pagination and sorting
* 🐬 MySQL / PostgreSQL integration
* 🐳 Docker support
* 🧪 More comprehensive unit and integration tests
* 🚀 Deployment to a cloud platform

---

# 👨‍💻 Author

### Sandeep

**GitHub:**
https://github.com/K-Sandeep07

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐.

**Built with Java + Spring Boot + JdbcTemplate + H2 🚀**
