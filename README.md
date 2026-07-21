# Module Title: IN2201 - Software Engineering / Maven Session Lab 05
* Student Name: Vihanga chathum
* Registration Number: 245539N
* Group: Group-1

## Project Summary
This is a Spring Boot CRUD application built and managed using Apache Maven. It implements a REST API for a 'Student' domain entity supporting Create, Read, Update, and Delete operations using an H2 in-memory database and layered architecture (Controller, Service, Repository, Model).

## Instructions to Build and Run
Open a command prompt in the project root directory and execute the following Maven commands:
* `mvn clean` - Cleans the target directory.
* `mvn compile` - Compiles the source code.
* `mvn test` - Executes the tests.
* `mvn package` - Packages the app into a JAR file.
* `mvn install` - Installs the JAR to the local repository.
* `mvn spring-boot:run` - Starts the Spring Boot application on port 8080.

## API Endpoints
* POST `/api/items` - Create a student
* GET `/api/items` - Get all students
* GET `/api/items/{id}` - Get student by ID
* PUT `/api/items/{id}` - Update student by ID
* DELETE `/api/items/{id}` - Delete student by ID