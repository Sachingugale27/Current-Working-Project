# Employee Management System

[![Java](https://shields.io)](https://openjdk.org)
[![MySQL](https://shields.io)](https://mysql.com)
[![JDBC](https://shields.io)](https://oracle.com)
[![Bootstrap](https://shields.io)](https://getbootstrap.com)

A layered **Employee Management System** built with **Core Java (Java 21)**, **JDBC**, **MySQL**, and a **vanilla HTML5 / CSS3 / Bootstrap 5 / JavaScript** frontend. It runs both as an **interactive Console CLI** and as a **zero-framework Web Dashboard** powered by Java's built-in `com.sun.net.httpserver.HttpServer`.

**Author:** Sachin Gugale 27

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [OOP & Backend Design](#oop--backend-design)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Setup & Running](#setup--running)
- [REST API Reference](#rest-api-reference)
- [Database Schema](#database-schema)
- [Important Notes](#important-notes)

---

## Features

- **Full CRUD Management**: Create, read, update, and delete employee records with input validation and unique-email enforcement.
- **Dual User Interfaces**:
  - **Web Dashboard (`http://localhost:5173` via Vite dev server or `http://localhost:8085` directly)**: KPI summary cards, live keyword search, department filter pills, Add/Edit/Profile/Delete modals, toast notifications, and one-click **CSV export**.
  - **Interactive Console CLI**: 9-option terminal menu with formatted ASCII tables, department filtering, payroll analytics, and an interactive **OOP Polymorphism Bonus Demo**.
  - **Combined Mode**: Run the HTTP web server in a background thread alongside the Console CLI in the foreground.
- **Real-Time Analytics**: Total headcount, monthly payroll sum, average salary, and per-department employee counts.
- **SQL Injection Protection**: Parameterized JDBC `PreparedStatement` queries across all database operations.

---

## Architecture

The application follows a clean 4-layer architecture separating presentation, business rules, data access, and persistence:

```mermaid
flowchart TD
    subgraph Presentation["Presentation Layer"]
        WEB["Web UI (HTML5 / Bootstrap 5 / JS Fetch)"]
        HTTP["EmployeeWebServer (com.sun.net.httpserver :8085)"]
        CLI["EmployeeConsoleApp (Scanner CLI)"]
        WEB -->|REST JSON| HTTP
    end

    subgraph Business["Service & Domain Layer"]
        SVC["EmployeeService (Validation & Business Rules)"]
        MOD["Models: Employee, FullTimeEmployee, ContractEmployee"]
        EXC["Custom Exceptions (InvalidEmployeeData / EmployeeNotFound / Database)"]
    end

    subgraph DataAccess["Data Access Layer"]
        DAO["EmployeeDAO Interface & EmployeeDAOImpl (JDBC)"]
        DB["DBConnection (Singleton + db.properties)"]
    end

    subgraph Storage["Persistence"]
        MYSQL[("MySQL Database: employee")]
    end

    HTTP --> SVC
    CLI --> SVC
    SVC --> MOD
    SVC --> EXC
    SVC --> DAO
    DAO --> DB
    DB --> MYSQL
```

---

## OOP & Backend Design

| Concept | Implementation |
| :--- | :--- |
| **Encapsulation** | `Employee` keeps all fields (`id`, `name`, `email`, `department`, `role`, `salary`, `phone`) `private` with constructors, getters/setters, and `EmployeeService` validation. |
| **Abstraction** | `EmployeeDAO` defines the persistence contract decoupled from `EmployeeDAOImpl` JDBC details. |
| **Inheritance & Polymorphism** | `FullTimeEmployee` (15% + medical allowance) and `ContractEmployee` (5% completion bonus) extend `Employee` (10% default) and override `calculateBonus()` (demonstrated in Console CLI Option 8). |
| **Singleton Pattern** | `DBConnection` centralizes `db.properties` loading, driver registration, and connection creation via `DBConnection.getInstance()`. |
| **Custom Exceptions** | Checked exceptions (`InvalidEmployeeDataException`, `EmployeeNotFoundException`, `DatabaseException`) cleanly separate validation, lookup, and SQL failures. |

---

## Tech Stack

- **Backend**: Java 21, Core Java (`com.sun.net.httpserver`, `java.sql.*`, `java.util.regex`)
- **Database**: MySQL 8.0+, MySQL Connector/J (`lib/mysql-connector-j.jar` / Maven `9.5.0`)
- **Frontend**: HTML5, CSS3 (`Plus Jakarta Sans`), Bootstrap 5.3.3, Bootstrap Icons 1.11.3, ES6+ JavaScript (`Fetch API`), and Vite dev server (`frontend/`)
- **Database Hosting**: Docker Compose (`mysql:8.0`) with automatic `schema.sql` initialization
- **Build Tools**: Windows `.bat` scripts (`javac`) and Maven (`pom.xml`)

---

## Project Structure

```text
EmployeeManagementSystem/
├── src/
│   ├── Employeemanagementsystem.java         # Entry point (--web, --console, or interactive launcher)
│   ├── db.properties                         # JDBC URL, username, password, driver config (git-ignored)
│   ├── db.properties.example                 # Example JDBC config matching Docker Compose
│   └── com/ems/
│       ├── console/EmployeeConsoleApp.java   # 9-option Console CLI with ASCII table output
│       ├── dao/
│       │   ├── EmployeeDAO.java              # DAO interface
│       │   └── EmployeeDAOImpl.java          # JDBC PreparedStatement/ResultSet implementation
│       ├── exception/
│       │   ├── DatabaseException.java
│       │   ├── DuplicateEmailException.java
│       │   ├── EmployeeNotFoundException.java
│       │   └── InvalidEmployeeDataException.java
│       ├── model/
│       │   ├── Employee.java                 # Base model + JSON serialization & default bonus
│       │   ├── FullTimeEmployee.java         # Subclass overriding calculateBonus()
│       │   └── ContractEmployee.java         # Subclass overriding calculateBonus()
│       ├── service/EmployeeService.java      # Validation, duplicate email check, error mapping
│       ├── util/DBConnection.java            # Singleton JDBC connection utility
│       └── web/EmployeeWebServer.java        # Built-in HTTP server + REST API + static file server
├── frontend/
│   ├── index.html                            # Bootstrap 5 dashboard & CRUD modals
│   ├── css/styles.css                        # Custom dashboard styling
│   ├── js/app.js                             # Fetch API integration, search/filter, CSV export
│   ├── package.json                          # Vite dev server scripts
│   └── vite.config.js                        # Vite config (port 5173 + /api proxy to :8085)
├── lib/                                      # Bundled MySQL Connector/J & runtime JARs
├── docker-compose.yml                        # MySQL 8.0 service on port 3306 + healthcheck
├── .env.example                              # Example environment variables for Docker & JDBC
├── schema.sql                                # DDL, sample seed data, and stored procedures
├── pom.xml                                   # Maven project configuration (Java 21)
├── compile.bat                               # Windows javac build script -> bin/
├── run-web.bat                               # Windows launcher for Web Dashboard
└── run-console.bat                           # Windows launcher for Console CLI
```

---

## Prerequisites

- **JDK 21** (or compatible JDK; `pom.xml` targets Java 21)
- **Docker & Docker Compose** (for MySQL 8.0 on port `3306`)
- **Node.js & npm** (for running the `frontend/` Vite dev server on port `5173`)
- **Maven** *(optional, if building via `pom.xml` instead of `compile.bat`)*

---

## Setup & Running

### Quick Start (4-Step Workflow)

1. **Start MySQL 8.0 via Docker Compose** (auto-initializes `schema.sql` on first boot):
   ```bash
   docker compose up -d
   ```
2. **Navigate to the frontend folder** and install dependencies (first time only):
   ```bash
   cd frontend
   npm install
   ```
3. **Start the Vite dev server** (`http://localhost:5173`, proxying `/api` to `http://127.0.0.1:8085`):
   ```bash
   npm run dev
   ```
4. **Compile and run the Java backend** (`src/Employeemanagementsystem.java`) from the project root:
   ```powershell
   compile.bat
   java -cp "bin;lib\*" Employeemanagementsystem --web
   ```
   *(Or run `java -cp "bin;lib\*" Employeemanagementsystem` without flags to choose Console, Web, or Combined Mode interactively.)*

### Alternative Build & Run Options

#### Option A: Windows Batch Scripts (`compile.bat`)

1. **Compile** all Java sources into `bin/` and copy `db.properties`:
   ```bat
   compile.bat
   ```
2. **Start the Web Dashboard** (opens `http://localhost:8085`):
   ```bat
   run-web.bat
   ```
3. **Or Start the Console CLI**:
   ```bat
   run-console.bat
   ```
4. **Or Launch Interactive Mode Selector** (supports Web, Console, or Both):
   ```powershell
   java -cp "bin;lib\*" Employeemanagementsystem
   ```

#### Option B: Maven (`pom.xml`)

```powershell
mvn compile
mvn exec:java -Dexec.mainClass="Employeemanagementsystem"
```

*(If running `java` directly from Maven's `target/classes`, include the JARs from `lib/` on the classpath.)*

---

## REST API Reference

Served by `EmployeeWebServer` on port `8085`:

| Method | Endpoint | Query / Body | Description |
| :--- | :--- | :--- | :--- |
