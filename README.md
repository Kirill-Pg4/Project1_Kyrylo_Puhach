
# Task 1: Java + Spring Boot (First Project)

Hello! This repository contains my solution for **Task 1**. It’s a lightweight web application built with Java and Spring Boot, created to showcase basic **controllers** and **Thymeleaf** template rendering.

## Tech Stack
- **Java 21**
- **Spring Boot**
- **Thymeleaf**
- **Maven**

## Running the Project
1. Open the project in your preferred IDE.
2. Start the application using the Maven Wrapper:
   ```bash
   ./mvnw spring-boot:run


3. Once the build finishes, the app will be available at `http://localhost:8080`.

## Implemented Use Cases

Below are the endpoints implemented according to the assignment requirements:

### 1) Home (Root) Page

* **URL:** `http://localhost:8080/`
* **What it does:** Returns a simple text response provided by the controller.
* **Screenshot:**
  ![Root Page Screenshot](screenshots/root.png)

### 2) Greeting Page (Default)

* **URL:** `http://localhost:8080/greeting`
* **What it does:** Renders a greeting page using a default name value.
* **Screenshot:**
  ![Greeting Page Screenshot](screenshots/greeting.png)

### 3) Greeting Page (With Query Parameter)

* **URL:** `http://localhost:8080/greeting?name=Student`
* **What it does:** Renders the same greeting page, but injects the name passed via the `name` query parameter.
* **Screenshot:**
  ![Custom Greeting Screenshot](screenshots/greeting-student.png)

