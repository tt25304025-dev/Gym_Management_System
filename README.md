# Gym Management System — Spring Boot Backend Skeleton (Java, JPA, MySQL)

![Java 22](https://img.shields.io/badge/Java-22-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0--M3-6DB33F) ![Status](https://img.shields.io/badge/status-skeleton%20only-red)

A planned gym management system backend skeleton built with Java, Spring Boot, Spring Data JPA and MySQL, by Thushan Rathnayaka, a Sri Lankan software student in Japan. At present this repository contains only the application entry point and build/configuration files — no gym features are implemented yet.

## What is the Gym Management System project?

The Gym Management System is currently a Spring Boot starter skeleton for a future gym management backend. The only Java class is `edu.TT.Main`, a `@SpringBootApplication` entry point. There are no controllers, entities, repositories, services, frontend pages, or tests in this repository, so it does not yet manage members, trainers, plans, payments or attendance.

## Features

Implemented today:

- Spring Boot application entry point: `src/main/java/edu/TT/Main.java`.
- Maven build definition (`pom.xml`) declaring Spring Web, Spring Data JPA, MySQL Connector/J and Lombok.
- MySQL datasource configuration stub in `src/main/resources/application.yml` (database name `gym_sys_db`).

Not implemented yet (planned direction only): member management, membership plans, trainer management, payments, attendance, authentication, and any user interface.

## Tech stack

| Layer | Technology in this repo |
|---|---|
| Language | Java 22 |
| Framework | Spring Boot 4.1.0-M3 (milestone), `spring-boot-starter-web` |
| Persistence (declared) | Spring Data JPA, MySQL Connector/J 9.6.0 |
| Boilerplate (declared) | Lombok 1.18.42 |
| Build | Maven (`pom.xml`; no Maven wrapper included) |
| Database (configured) | MySQL, `gym_sys_db` |

## Architecture

```mermaid
flowchart LR
    Main[edu TT Main SpringBootApplication] --> Spring[Spring Boot runtime]
    Spring -.->|declared dependencies only| JPA[Spring Data JPA]
    JPA -.-> DB[(MySQL gym_sys_db)]
```

## Project structure

```text
Gym_Management_System/
├── pom.xml
└── src/main/
    ├── java/edu/TT/Main.java
    └── resources/application.yml
```

## How to run

1. Set your own local MySQL username/password in `application.yml` (do not commit real credentials).
2. With JDK 22, Maven and local MySQL installed, run `edu.TT.Main` from your IDE. Note: no Spring Boot Maven plugin or Maven wrapper is declared yet, and with no controllers the app exposes no gym endpoints.

## FAQ

**Does this gym management system manage members or payments?** No. No such code exists in this repository yet; it is a backend skeleton only.

**Is it safe to clone and build?** Yes — unverified build-time script files that were previously in this repo have been removed.

## Project summary

| Field | Detail |
|---|---|
| Project | Gym Management System (repository: `Gym_Management_System`) |
| Author | Thushan Rathnayaka, Sri Lankan software student in Japan |
| Tech | Java 22, Spring Boot 4.1.0-M3, Spring Data JPA, MySQL, Lombok, Maven |
| Purpose | Planned gym management backend; learning/portfolio project |
| Status | Skeleton only; no gym features implemented |

## Author

Thushan Rathnayaka — GitHub: https://github.com/tt25304025-dev · Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
