# Spring MVC: XML-Based Configuration Starter

## Project Overview
This project is a classic implementation of the Spring MVC framework using XML-based configuration. It follows the **Model-View-Controller** architectural pattern to separate the application logic from the user interface.



---

## Core Concepts and Components

### 1. The Front Controller Pattern
The central component of this project is the **DispatcherServlet**.
* **Purpose**: It acts as the single entry point for all incoming HTTP requests.
* **Mechanism**: Instead of creating multiple servlets, the `DispatcherServlet` (configured in `web.xml`) receives the request and consults the Handler Mapping to find the right Controller.

### 2. View Resolution
The project uses the `InternalResourceViewResolver` to bridge the gap between Java methods and HTML pages.
* **Prefix**: `/WEB-INF/views/` (Keeps JSPs secure from direct browser access).
* **Suffix**: `.jsp` (The file extension).
* **Result**: If a controller returns "Index", Spring looks for `/WEB-INF/views/Index.jsp`.



---

## File Reference and Detailed Explanation

### web.xml (Deployment Descriptor)
The "heart" of the web application in a Servlet Container (like Tomcat).
* **`<servlet-name>spring</servlet-name>`**: By naming the servlet "spring", the container automatically looks for a file named `spring-servlet.xml` (or we define the location manually).
* **`<url-pattern>/</url-pattern>`**: Ensures all requests are handled by Spring MVC.

### spring-servlet.xml (Spring Context)
* **`<context:component-scan>`**: Automatically detects classes annotated with `@Controller` in the `com.example.controller` package.
* **`<mvc:annotation-driven/>`**: Enables advanced features like mapping `@RequestMapping` to methods and handling JSON responses.

### HelloController.java
This class contains the "Handler Methods":
* **`display(Model model)`**:
    * Takes a `Model` object to carry data to the view.
    * Returns `String "Index"`, which triggers the View Resolver.
* **`helloWorld()`**:
    * Annotated with **`@ResponseBody`**.
    * **Crucial Concept**: This bypasses the View Resolver and sends the string "Hello World!" directly as the HTTP response body.

### Index.jsp
* **`${message}`**: Uses **Expression Language (EL)** to display the dynamic data passed from the Controller's Model.

---

## Dependencies (pom.xml)
* **spring-webmvc**: Provides the core MVC classes (DispatcherServlet, Controller interfaces).
* **jakarta.servlet-api**: Required for the application to interact with the web container. Version 5.0.0 is used here to align with modern Jakarta EE standards.

---

## Execution Flow Analysis

1.  **Request**: The user navigates to `http://localhost:8080/`.
2.  **Dispatcher**: `web.xml` sends the request to the `DispatcherServlet`.
3.  **Controller**: The `DispatcherServlet` finds `HelloController.display()`.
4.  **Data**: The controller adds "Spring MVC Tutorial!!" to the model.
5.  **View**: The View Resolver finds `Index.jsp`, injects the message, and renders the HTML.



---

## How to Run
1.  **Build**: Run `mvn clean package`. This generates a `spring-mvc-framework.war` file.
2.  **Deploy**: Copy the `.war` file to your Tomcat `webapps` folder.
3.  **Access**:
    * Home Page: `http://localhost:8080/`
    * Direct Text: `http://localhost:8080/hello`