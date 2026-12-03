# First REST API with Spring Boot, H2 & Swagger

A RESTful API built with Spring Boot for managing products (CRUD operations), featuring an in-memory H2 database, custom exception handling, and interactive API documentation via Swagger UI.

## Technologies Used
* Java 17+
* Spring Boot (Spring Web, Spring Data JPA)
* H2 In-Memory Database
* Springdoc OpenAPI (Swagger UI)
* Maven

## API Endpoints
* `POST /api/v1/products` — Create a new product
* `GET /api/v1/products` — Retrieve all products
* `GET /api/v1/products/{id}` — Retrieve a product by ID
* `PUT /api/v1/products/{id}` — Update an existing product
* `DELETE /api/v1/products/{id}` — Delete a product by ID

## How to Run
1. Clone the repository: `git clone https://github.com/wenstrx/First-Rest-Api-Spring.git`
2. Run `FirstRestApiSpringApplication`.
3. Access Swagger UI at `http://localhost:8080/swagger-ui/index.html` or H2 Console at `http://localhost:8080/console` (JDBC URL: `jdbc:h2:mem:testdb`).

## Screenshots & Verification

### 1. Creating a Product (`POST /api/v1/products` — `201 Created`)
Testing product creation in Swagger UI and receiving a `201 Created` response with the generated ID:

<img width="1416" height="915" alt="Screenshot 2026-12-02 133244" src="https://github.com/user-attachments/assets/dafe4ffe-3e40-42b9-8e88-b34cb8e092c7" />


### 2. Handling Non-Existent Product (`GET /api/v1/products/{id}` — `404 Not Found`)
Requesting a non-existent product ID returns a structured `404 Not Found` error message:

<img width="1414" height="935" alt="Screenshot 2026-12-02 133457" src="https://github.com/user-attachments/assets/7679bca2-b875-4e04-aade-a22b01182a80" />

### 3. Verifying Data in H2 Console (`/console`)
Querying the `PRODUCTS` table in the H2 in-memory database confirms the record was persisted:

<img width="868" height="426" alt="Screenshot 2026-12-02 133723" src="https://github.com/user-attachments/assets/b690d595-d3f7-4b89-a828-fd3823a7691c" />
