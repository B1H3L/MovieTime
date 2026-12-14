<div align="center">

# MovieTime

**A web application to manage a movie theater**

![Java](https://img.shields.io/badge/Java-8-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?logo=thymeleaf&logoColor=white)

</div>

## Overview

A team project built with Spring Boot. It keeps the movie catalog with posters and trailers, manages screening rooms and employees, and exports PDF reports.

> The user interface is in Spanish.

## Features

- **Movies:** create, edit and delete, with genres, synopsis, release date, poster and trailer.
- **Rooms:** room type and number of seats.
- **Employees:** registration and maintenance.
- **Reports:** movie and room reports with JasperReports, viewed on screen or exported to PDF.
- **Sign in:** form login with Spring Security and BCrypt passwords.

## Tech stack

Spring Boot 2.7, Spring Data JPA, Spring Security, Thymeleaf, MySQL and JasperReports.

## Getting started

Requires Java 8 and MySQL.

```sql
CREATE DATABASE movietime;
```

Set your database user and password in `src/main/resources/application.properties`, then run:

```bash
./mvnw spring-boot:run       # Windows: .\mvnw.cmd spring-boot:run
```

Open `http://localhost:8080/login`. The repository has no initial data: before using it, add a user with a BCrypt password and the lookup values (roles, genres, room types and districts) to the database.

## Project structure

```text
src/main/java/com/sistema/trailers/
  controller/    Web controllers and security configuration
  models/        JPA entities
  repository/    Spring Data JPA
  service/       File storage and user details
src/main/resources/
  templates/     Thymeleaf views
  reportes/      JasperReports designs
assets/          Uploaded posters
```
