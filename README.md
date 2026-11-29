[CodingFactory_README.md](https://github.com/user-attachments/files/35580132/CodingFactory_README.md)
# CodingFactory — Java Spring Boot Microservices & Angular

**Portfolio project | Mohamed Aziz Zarrouk — Software Engineering, ESPRIT**

CodingFactory is a learning-platform university project built with Java, Spring Boot, Angular and MongoDB. This repository preserves the original collaborative project, while this branch highlights **the course-management and shopping-cart features that I personally developed**.

> **My contribution:** I implemented the **Formation (training-course management)** and **Panier (shopping cart)** Java/Spring Boot microservices, their REST-based integration, and related Angular course-management and cart interfaces. Other modules are part of the broader student project and should not be mistaken for my individual work.

## Tech stack

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.2-6DB33F?logo=springboot&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-Frontend-DD0031?logo=angular&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-Spring_Data-47A248?logo=mongodb&logoColor=white)

- **Backend:** Java 17, Spring Boot, Spring Web, Spring Data MongoDB, Maven
- **Frontend:** Angular, TypeScript
- **Architecture:** REST APIs, separate controller/service/repository layers, HTTP communication between microservices, DTOs
- **Team infrastructure:** API Gateway and Eureka are present elsewhere in the project

## My implementation

### Course management — `FormationMicroService`

I implemented a Spring Boot service for creating, updating, deleting, and retrieving courses. It includes a REST controller, service layer, MongoDB-backed repository, and course entity.

| Method | Endpoint | Function |
| --- | --- | --- |
| `POST` | `/api/formations/add` | Create course |
| `PUT` | `/api/formations/update/{id}` | Update course |
| `DELETE` | `/api/formations/delete/{id}` | Delete course |
| `GET` | `/api/formations/all` | List courses |
| `GET` | `/api/formations/get/{id}` | Retrieve course |

**Code:** [FormationController.java](BACKEND/PiDev-BackEnd/FormationMicroService/src/main/java/tn/esprit/formationmicroservice/Controllers/FormationController.java) · [FormationService.java](BACKEND/PiDev-BackEnd/FormationMicroService/src/main/java/tn/esprit/formationmicroservice/Services/FormationService.java)

### Shopping cart — `PanierMicroService`

I implemented user carts, adding and removing courses, recalculating totals, and clearing carts. The cart service fetches course information from the Formation service using an HTTP request. An OpenFeign client interface is also present in this branch; the inspected `PanierService` uses `RestTemplate` for course lookup.

| Method | Endpoint | Function |
| --- | --- | --- |
| `GET` | `/api/panier/{userId}` | Get or create cart |
| `POST` | `/api/panier/{userId}/add/{formationId}` | Add course |
| `DELETE` | `/api/panier/{userId}/remove/{formationId}` | Remove course |
| `DELETE` | `/api/panier/{userId}/clear` | Empty cart |

**Code:** [PanierController.java](BACKEND/PiDev-BackEnd/PanierMicroService/src/main/java/tn/esprit/paniermicroservice/Controllers/PanierController.java) · [PanierService.java](BACKEND/PiDev-BackEnd/PanierMicroService/src/main/java/tn/esprit/paniermicroservice/Services/PanierService.java) · [FormationClient.java](BACKEND/PiDev-BackEnd/PanierMicroService/src/main/java/tn/esprit/paniermicroservice/Client/FormationClient.java)

### Angular frontend

My branch also includes interfaces for course creation, editing, listing, statistics, and cart interaction under [FRONTEND/src/app](FRONTEND/src/app).

## How the features fit together

```text
             Angular frontend
                   |
                REST APIs
                   |
      +------------+-------------+
      |                          |
FormationMicroService     PanierMicroService
Course CRUD              Cart operations / totals
      |                          |
    MongoDB                    MongoDB
      ^                          |
      +------ HTTP course lookup-+
```

The wider team project also includes an API gateway, Eureka discovery, and other services. This diagram focuses on the components I implemented.

## Project structure

```text
BACKEND/PiDev-BackEnd/
  FormationMicroService/
    src/main/java/.../Controllers, Services, Repositories, Entities
  PanierMicroService/
    src/main/java/.../Controllers, Services, Repositories, Entities, Client, dto
  Gateway/              # broader team project
  eurekaServer/         # broader team project
  ...
FRONTEND/src/app/
  formation/
  panier/
```

## Running locally

Prerequisites: **JDK 17**, **Maven**, **MongoDB**, **Node.js/npm**, and **Angular CLI**.

1. Configure the MongoDB connections and server ports in the microservices' `src/main/resources/application.properties` files.
2. Open `BACKEND/PiDev-BackEnd/FormationMicroService` and run `mvn spring-boot:run`.
3. In another terminal, open `BACKEND/PiDev-BackEnd/PanierMicroService` and run `mvn spring-boot:run`.
4. Open `FRONTEND`, run `npm install`, and then run the Angular development command defined by its `package.json` (usually `npm start` or `npx ng serve`).
5. Check the backend endpoints, proxy configuration and inter-service URLs. In the inspected branch, the cart service points to `http://localhost:8082/api/formations`.

**Project status:** Preserved university implementation. The full end-to-end build and runtime have not yet been verified independently. Configuration changes may be required before the entire application runs.

## What I would improve next

- Add automated tests for service logic and HTTP endpoints.
- Replace hard-coded service URLs with environment-based configuration.
- Improve validation and HTTP error handling.
- Document sample requests and responses.
- Add screenshots and containerized development setup after testing.

## Credits and original source

This is an imported version of the collaborative ESPRIT project [ilyeschaabani/Pidev](https://github.com/ilyeschaabani/Pidev). The original repository history and teammates' contributions are retained. **My highlighted contributions:** course-management microservice, shopping-cart microservice, their integration, and the related Angular UI.

---

**Mohamed Aziz Zarrouk** · [GitHub](https://github.com/Zarrouk18) · [LinkedIn](https://www.linkedin.com/in/azizzarrouk/)
