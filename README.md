# Online Shopping Application

A Java-based online shopping web application built using Spring MVC, Spring Security, Hibernate and JSP. The application demonstrates the core e-commerce workflow, including product browsing, user registration and authentication, shopping cart management, and order processing.

> **Project status:** This repository contains the existing legacy implementation. A modernization initiative is planned to evolve it into a more contemporary full-stack application. The proposed improvements are documented in the [Modernization Roadmap](#modernization-roadmap) and are not represented as completed features.

**Repository:** https://github.com/SauravSantara/online-shopping

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Application Architecture](#application-architecture)
- [Engineering Complexities](#engineering-complexities)
- [Key Learnings](#key-learnings)
- [Project Structure](#project-structure)
- [Application Screenshots](#application-screenshots)
- [Getting Started](#getting-started)
- [Current Implementation and Design Notes](#current-implementation-and-design-notes)
- [Modernization Roadmap](#modernization-roadmap)
- [Learning Objectives](#learning-objectives)

---

## Overview

This application implements a traditional server-rendered e-commerce workflow.

Customers can browse products, explore product categories, register and log in, manage their shopping carts, and proceed through the checkout workflow. Administrative functionality supports product management.

The codebase is organised into two Maven modules:

- **`shoppingbackend`**: Contains the backend domain model, persistence and service-layer functionality.
- **`onlineshopping`**: Contains the web application, MVC controllers, views, security configuration and web-flow definitions. It consumes `shoppingbackend` as a Maven dependency.

The application uses a layered architecture to separate web requests, business logic and persistence concerns.

## Features

### Customer functionality

- User registration and authentication.
- Role-based access control.
- Browse the product catalogue.
- Browse and filter products by category.
- View individual product details.
- Add products to a shopping cart.
- Update quantities and remove cart items.
- Manage customer addresses.
- Complete the multi-step checkout workflow.
- View order-related information.

### Administrative functionality

- Manage product information.
- Add and update products.
- Deactivate products using the application's active/inactive status.
- Manage product images.

### Application functionality

- Multi-step registration and checkout flows using Spring Web Flow.
- Server-rendered views using JSP.
- Dynamic UI interactions using jQuery and Bootstrap.
- Tabular data presentation using DataTables.
- Hibernate-based persistence.
- Transaction management through Spring ORM.

*Note: The feature list describes functionality present in the codebase. Some workflows may depend on local database configuration and test data.*

## Technology Stack

| Area | Technology |
|---|---|
| Language | Java 11 |
| Build | Maven |
| Web framework | Spring MVC 5.2 |
| Security | Spring Security 5.2 |
| Workflow | Spring Web Flow |
| ORM | Hibernate 5.4 |
| Database | H2 |
| Persistence integration | Spring ORM |
| View technology | JSP, JSTL |
| Frontend | HTML, CSS, JavaScript, jQuery |
| UI framework | Bootstrap |
| Tabular UI | DataTables |
| JSON processing | Jackson |
| Logging | SLF4J, Logback |
| Validation | Bean Validation / Hibernate Validator |
| Testing dependency | JUnit 4 |

The versions above reflect the dependencies declared in the current Maven configuration, rather than a claim that every dependency is the latest available version.

## Application Architecture

The application follows a layered, modular monolithic architecture.

```text
                 Browser / Client
                        |
                        v
              Spring MVC Controllers
                        |
                        v
                Service Layer
                        |
                        v
                 DAO Layer
                        |
                        v
                Hibernate ORM
                        |
                        v
                   H2 Database
```

The web application and backend are maintained as separate Maven modules:

```text
online-shopping/
|
+-- onlineshopping/       # Web application (WAR)
|   +-- Controllers
|   +-- Services
|   +-- Security
|   +-- Exception handling
|   +-- JSP views
|   +-- Spring configuration
|
+-- shoppingbackend/      # Backend library (JAR)
    +-- Domain models
    +-- DAO implementations
    +-- Persistence configuration
    +-- Database configuration
```

The `onlineshopping` module depends on the `shoppingbackend` module. The backend module is a library packaged as a JAR, not a separately deployed microservice.

## Engineering Complexities

Building this application involved more than implementing individual CRUD operations. The main challenge was integrating multiple layers of a traditional Java web application while keeping the e-commerce workflows consistent across the application.

The following were some of the key engineering complexities involved:

### 1. Separating the application into multiple Maven modules

The application is organised into two Maven modules: `onlineshopping` and `shoppingbackend`.

- `onlineshopping` acts as the web layer, containing Spring MVC controllers, JSP views, security configuration and workflow definitions.
- `shoppingbackend` contains backend functionality such as domain models, persistence-related code and business logic.

One important consideration was maintaining the dependency between these modules and ensuring that the backend module was correctly packaged and available to the web application.

This introduced the need to understand Maven dependency management, module build order and the distinction between a deployable WAR and a reusable JAR.

### 2. Managing interactions between multiple application layers

The application follows a layered architecture involving controllers, services, DAOs and Hibernate persistence.

A user action often involves several layers:

1. A request reaches the Spring MVC controller.
2. The controller delegates the operation to the appropriate service.
3. The service applies the relevant business logic.
4. The DAO interacts with the database through Hibernate.
5. The result is returned through the service and controller to the view.

Maintaining clear responsibilities between these layers was important to avoid mixing presentation logic, business rules and database operations.

### 3. Implementing the shopping cart and order workflow

An e-commerce application involves several related domain objects, including users, products, cart items, orders, order items and customer addresses.

The complexity lies in maintaining consistency between these objects as a customer moves through the purchasing workflow.

For example, cart operations need to support adding products, updating quantities and removing items. Checkout then needs to transition the customer's shopping activity into an order-related workflow.

This required understanding the relationships between domain entities and how those relationships are represented and persisted using Hibernate.

### 4. Handling multi-step workflows

Registration and checkout are not single-request operations. They involve multiple steps and require application state to be maintained as the user progresses through the workflow.

Spring Web Flow is used to define and manage these multi-step interactions.

Working with these flows required understanding how requests transition between states, how information is carried across steps, and how the application reaches the appropriate completion state.

### 5. Integrating authentication, authorization and application functionality

The application uses Spring Security to handle authentication and role-based access control.

An important architectural consideration is that authentication and authorization are different responsibilities:

- Authentication establishes the identity of the user.
- Authorization determines which application functionality that user is permitted to access.

Security configuration therefore needs to work consistently with the application's controllers, user model and role-based functionality.

### 6. Managing persistence and database interactions

Hibernate is used to map application domain objects to relational database records, while H2 provides the database layer.

This required understanding entity relationships, object persistence, database configuration and transaction management.

It also highlighted the importance of keeping database access within the persistence layer rather than allowing database-specific logic to spread throughout the application.

### 7. Connecting the server-rendered frontend with backend functionality

The application uses JSP, JavaScript, jQuery and Bootstrap to provide the user interface.

The frontend needs to interact with Spring MVC controllers while preserving the expected application flow. Some interactions also use asynchronous requests and JSON responses.

This required understanding how server-side rendering, client-side interactions, request handling and response formats work together in a traditional Java web application.

---

## Key Learnings

Developing this project gave me practical experience with the end-to-end development of a Java-based web application. Some of the most important concepts I learned were:

### 1. Understanding the complete request lifecycle

I gained a better understanding of how a request travels through a Java web application, from the browser to the controller, service and persistence layers, and eventually back to the user interface.

This helped me appreciate the importance of separation of concerns and why a well-defined layered architecture makes an application easier to maintain and extend.

### 2. Applying object-oriented design to a real business domain

Working with users, products, shopping carts, orders and addresses helped me understand how to translate real-world business concepts into domain models and their relationships.

I learned that good object-oriented design is not simply about creating classes. It is about defining responsibilities, relationships and boundaries that reflect the actual business behaviour.

### 3. Understanding ORM and transaction management

Working with Hibernate gave me practical exposure to entity mapping, persistence operations, relationships and database transactions.

I learned how an ORM framework bridges the gap between an object-oriented application and a relational database, while also understanding why transaction boundaries and persistence behaviour need careful consideration.

### 4. Building stateful user workflows

Implementing registration and checkout workflows helped me understand how multi-step interactions are managed in server-side applications.

I gained experience with the challenges of maintaining user context and application state across multiple requests, rather than treating every request as an isolated operation.

### 5. Understanding application security fundamentals

Working with Spring Security helped me understand authentication, authorization, roles and access restrictions.

It also gave me a practical foundation for thinking about security as an application-wide concern rather than something that can be addressed only at the login screen.

### 6. Understanding how frontend and backend components work together

Working with JSP, JavaScript, jQuery and Bootstrap gave me experience integrating client-side interactions with server-side Java functionality.

I learned how browser requests, controller mappings, model data and rendered views fit together to deliver a complete user experience.

### 7. Appreciating maintainability and the importance of engineering practices

As the application brought together multiple frameworks and layers, I learned that making functionality work is only one part of software development.

Readable code, clear module boundaries, consistent configuration, meaningful exception handling and test coverage are equally important for keeping an application maintainable as it grows.

### Overall Takeaway

This project helped me build a strong foundation in Java web application development, particularly in Spring MVC, Hibernate, Spring Security, Maven and server-side application architecture.

More importantly, it helped me understand how individual technologies fit together to solve a complete business problem. It also gave me a practical baseline for exploring how an established application can be progressively modernized without losing sight of its existing business functionality.

## Project Structure

```text
online-shopping/
|
+-- onlineshopping/
|   +-- pom.xml
|   +-- src/
|       +-- main/
|           +-- java/
|           |   +-- com/niit/onlineshopping/
|           |       +-- controller/
|           |       +-- exception/
|           |       +-- handler/
|           |       +-- model/
|           |       +-- service/
|           |
|           +-- webapp/
|               +-- WEB-INF/
|                   +-- dispatcher-servlet.xml
|                   +-- spring-security.xml
|                   +-- web.xml
|                   +-- views/
|
+-- shoppingbackend/
|   +-- pom.xml
|   +-- src/
|       +-- main/
|           +-- java/
|           +-- resources/
|               +-- connection.properties
|               +-- logback.xml
|
+-- README.md
+-- .gitignore
```

*The structure above is a high-level representation. Individual packages and files may contain additional classes and configuration.*

## Application Screenshots

Screenshots below demonstrate the existing application running locally.

### 1. Registration and login

![Registration profile](docs/screenshots/registration_profile.png)
![Registration address](docs/screenshots/registration_address.png)
![Registration confirmation](docs/screenshots/registration_confirmation.png)
![Login page](docs/screenshots/login-page.png)

### 2. Home page and product catalogue

![Home page](docs/screenshots/home-page.png)
![Product catalogue](docs/screenshots/view_all_products.png)

### 3. Product details

![Product details](docs/screenshots/product-details.png)

### 4. Shopping cart

![Shopping cart](docs/screenshots/shopping-cart.png)

### 5. Checkout workflow

![Delivery address](docs/screenshots/delivery_address.png)
![Payment](docs/screenshots/payment.png)
![Order](docs/screenshots/order.png)

## Getting Started

### Prerequisites

The following tools are required to build and run the existing implementation:

- JDK 11
- Apache Maven
- A Java EE 8 / Servlet-compatible application server. **Example:** Tomcat 9
- H2 database **Version**: 1.4.197

### 1. Clone the repository

```bash
git clone https://github.com/SauravSantara/online-shopping.git
cd online-shopping
```

### 2. Build the backend module

The backend is packaged as a JAR and is consumed by the web application.

```bash
cd shoppingbackend
mvn clean install
```

This installs the backend artifact into the local Maven repository so that the web module can resolve it.

### 3. Build the web application

```bash
cd ../onlineshopping
mvn clean package
```

The generated WAR file will be available under:

```text
onlineshopping/target/onlineshopping.war
```

### 4. Database configuration

The backend currently uses H2.

The checked-in connection configuration contains:

```properties
jdbc.url=jdbc:h2:tcp://localhost/~/onlineshopping
jdbc.driver=org.h2.Driver
jdbc.dialect=org.hibernate.dialect.H2Dialect
jdbc.username=sa
jdbc.password=
```

The configured URL uses H2's TCP connection mode. The database service and the expected schema/data must be available before the application can use it.

### 5. Start H2 database
**Version**: 1.4.197

Start H2 TCP Server by executing the **h2-1.4.197.jar** file at 
```
C:\Users\<user>\.m2\repository\com\h2database\h2\1.4.197
```

Start the H2 Web Console through
```
localhost:8082
```

**Note**: This project uses the default H2 TCP port, 9092. The H2 Web Console uses 8082!

Use credentials mentioned at
```
shoppingbackend/src/main/resources/connection.properties
```

Hibernate is configured with:
```
hibernate.hbm2ddl.auto=update
```

When the application starts, Hibernate creates or updates the database schema.

To populate the application with sample data, refer to:
```
shoppingbackend/H2-DatabaseQueries.sql
```

**Important**: Do not run the entire script. Review the SQL statements. Only the INSERT statements will be required at most.

### 6. Deploy and run

Deploy the generated WAR to a compatible Java EE / Servlet application server.

Preferably Tomcat 9.

Copy the generated onlineshopping.war file from
```
onlineshopping/target/onlineshopping.war
```
to 
```
.\apache-tomcat-9.0.124\webapps
```

Then launch Tomcat by executing **startup.bat** at 
```
.\apache-tomcat-9.0.124\bin
```

Check the logs in Tomcat terminal!

### 7. Launch Application
URL used to access the application:
```text
http://localhost:8080/onlineshopping
```

---

## Current Implementation and Design Notes

This repository represents an earlier generation of a Java web application architecture. It uses XML-based Spring configuration, Spring MVC controllers, JSP views and Hibernate-based persistence.

Some areas that would benefit from further engineering work include:

- Moving from XML-heavy configuration towards convention-based configuration.
- Separating web-facing request/response models from persistence entities.
- Introducing a dedicated REST API layer.
- Improving exception handling and structured logging.
- Strengthening automated unit and integration test coverage.
- Improving database schema management and migration practices.
- Reviewing monetary calculations and persistence types.
- Reviewing query construction and input validation.
- Improving externalised configuration and secrets management.

These are identified improvement areas, not claims that the existing application already implements the proposed solutions.

## Modernization Roadmap

The next phase of this project is intended to modernize the application while retaining its core e-commerce domain and workflows.

The goal is to use the existing application as a functional baseline and progressively evolve its architecture.

| Existing implementation | Planned direction |
|---|---|
| Java 11 | Java 25 |
| XML-configured Spring MVC | Spring Boot |
| JSP, jQuery and server-rendered pages | Angular and TypeScript |
| MVC controllers returning views | REST APIs with DTOs |
| XML-based Spring Security | Modern Spring Security with JWT-based authentication and authorization |
| Hibernate with manual configuration | Spring Data JPA and modern Hibernate |
| H2 database | PostgreSQL |
| Manual schema management | Flyway database migrations |
| Limited automated tests | JUnit 5, Mockito and Testcontainers |
| Manual local setup | Docker and Docker Compose |
| No established CI/CD pipeline | GitHub Actions |

### Planned engineering improvements

Beyond framework and dependency upgrades, the modernization will focus on engineering concerns that are important in a real-world application:

1. **Authentication and authorization**
   - Secure password storage.
   - JWT-based access-token authentication.
   - Refresh-token lifecycle and revocation.
   - Role-based access control.
   - Resource ownership validation.

2. **Data integrity and concurrency**
   - Transaction boundaries around order and cart operations.
   - Stock validation during checkout.
   - Handling concurrent purchases and inventory updates.
   - Optimistic locking and database-level concurrency control.

3. **API design**
   - Resource-oriented REST endpoints.
   - Request validation and consistent error responses.
   - DTO-based request and response contracts.
   - API documentation using OpenAPI.

4. **Testing and delivery**
   - Unit tests for service-layer business logic.
   - Integration tests for persistence and API workflows.
   - Containerised local development dependencies.
   - Automated build and test execution through CI/CD.

5. **Observability**
   - Structured application logging.
   - Health checks and application metrics.
   - Better visibility into application errors and performance.

### Architectural direction

The initial modernization will retain a **modular monolith** rather than prematurely splitting the application into microservices.

This keeps the domain and deployment model manageable while allowing clear module boundaries, independent testing and future architectural evolution where justified by actual requirements.

> The roadmap is a plan. Items will be marked complete as they are implemented and verified.

## Learning Objectives

This project is also an opportunity to explore and demonstrate practical software engineering concepts:

- Designing layered Java applications.
- Applying object-oriented design and separation of concerns.
- Implementing authentication and authorization.
- Managing persistence and transaction boundaries.
- Designing RESTful APIs.
- Handling concurrent access to shared resources.
- Writing unit and integration tests.
- Building, packaging and deploying Java applications.
- Applying observability and maintainability practices.

---

## License

**N/A**

