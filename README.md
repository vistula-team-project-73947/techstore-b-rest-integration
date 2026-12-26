# TechStore-B - Cross-Application REST API Integration

## Student Information

- Student: Imam Hossain
- Student ID: 73947
- Assigned partner ID: 68899
- University: Vistula University
- Implementation: Both applications were implemented and deployed by Imam Hossain for the integration demonstration.

## Project Description

TechStore is an electronics marketplace consisting of two independently deployed Spring Boot applications. Each application manages its own products using CRUD operations and retrieves external products from the other application's backend REST API.

## Live Applications and Repositories

| Application | Live marketplace | Repository |
|---|---|---|
| TechStore-A | [Open](https://techstore-a-rest-integration.onrender.com/marketplace) | [GitHub](https://github.com/vistula-team-project-73947/techstore-a-rest-integration) |
| TechStore-B | [Open](https://techstore-b-rest-integration.onrender.com/marketplace) | [GitHub](https://github.com/vistula-team-project-73947/techstore-b-rest-integration) |

## Technologies

- Java 21
- Spring Boot
- Maven
- Spring Data JPA and Hibernate
- Thymeleaf
- REST API and JSON
- H2 for local development
- Separate Neon PostgreSQL databases for deployment
- Docker and Render

## Architecture

```mermaid
flowchart LR
    UA[Web Interface A] --> A[TechStore-A Backend]
    UB[Web Interface B] --> B[TechStore-B Backend]
    A --> DA[(PostgreSQL Database A)]
    B --> DB[(PostgreSQL Database B)]
    A -->|REST GET /api/products| B
    B -->|REST GET /api/products| A
```

Both applications communicate through HTTP REST APIs. Neither application accesses the other application's database directly.

## REST API Documentation

Base URL: https://techstore-b-rest-integration.onrender.com

| Method | Endpoint | Purpose | Expected status |
|---|---|---|---|
| GET | /api/products | Retrieve local products | 200 |
| GET | /api/products/{id} | Retrieve one product | 200 |
| POST | /api/products | Create a product | 201 |
| PUT | /api/products/{id} | Update a product | 200 |
| DELETE | /api/products/{id} | Delete a product | 204 |

Example GET request:

```http
GET /api/products
```

Example JSON response:

```json
[
  {
    "id": 1,
    "name": "Wireless Headphones",
    "category": "Accessories",
    "price": 299.99,
    "stock": 25
  }
]
```

Example POST request:

```http
POST /api/products
Content-Type: application/json
```

```json
{
  "name": "USB Keyboard",
  "category": "Accessories",
  "price": 99.99,
  "stock": 15
}
```

The API creates a product and returns its generated ID and product details.

## Local Setup

Requirements: Java 21 and Git.

Clone the repository:

```bash
git clone https://github.com/vistula-team-project-73947/techstore-b-rest-integration.git
cd techstore-b-rest-integration
```

Windows:

```cmd
mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Open the marketplace at:

http://localhost:8081/marketplace

Run both applications simultaneously to test the integration.

## Deployment Configuration

The applications are deployed separately using Docker on Render.

Environment variables:

- PORT
- DATABASE_JDBC_URL
- DATABASE_USERNAME
- DATABASE_PASSWORD
- PARTNER_API_BASE_URL

Database credentials are stored outside the repository.

## Failure Handling

If the external API is temporarily unavailable, the application displays a warning and continues to provide local product management.

Free hosting may introduce cold-start delays after inactivity.

## Integration Testing

- Local product API tested.
- Separate local and cloud databases configured.
- Bidirectional integration verified on localhost.
- Both public marketplaces verified displaying local and external products.
- External API unavailability tested locally.

## Screenshots

### TechStore-A Marketplace

![TechStore-A](docs/marketplace-a.png)

### TechStore-B Marketplace

![TechStore-B](docs/marketplace-b.png)
