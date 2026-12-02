# 🛒 Shopping Cart Backend System

A RESTful e-commerce backend application built using **Java, Spring Boot, Spring Security, Spring Data JPA, and MySQL**. This project provides backend functionality for managing users, products, shopping carts, cart items, and orders.

The application follows a layered architecture to maintain separation of concerns, improve code maintainability, and make the system easier to extend.

---

## 🚀 Tech Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Spring Boot | Backend application framework |
| Spring Web | REST API development |
| Spring Data JPA | Database operations and ORM |
| Hibernate | Object-relational mapping |
| MySQL | Relational database |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| Maven | Dependency and build management |
| ModelMapper | DTO and Entity mapping |
| Postman | API testing |


---

## ✨ Key Features

- **User Management:** User registration, login, and account management.
- **Authentication:** Secure login using Spring Security and JWT.
- **Role-Based Authorization:** Different access permissions for users and administrators.
- **Product Management:** Create, update, retrieve, and delete products.
- **Shopping Cart:** Create and manage customer shopping carts.
- **Cart Items:** Add products, update quantities, and remove items.
- **Order Management:** Manage customer orders and their associated items.
- **Database Relationships:** Entity relationships using JPA annotations.
- **DTO Pattern:** Separate API request/response objects from database entities.
- **Input Validation:** Validate incoming request data.
- **Exception Handling:** Centralized handling of application errors.
- **RESTful APIs:** HTTP methods and appropriate response status codes.

---

## 🏗️ Project Architecture

The application follows a layered architecture:

```text
Client (Postman / Frontend)
          |
          v
    REST Controllers
          |
          v
      Service Layer
          |
          v
    Repository Layer
          |
          v
       MySQL DB
```

### Responsibilities of Each Layer

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses |
| Service | Contains business logic |
| Repository | Performs database operations |
| Entity | Represents database tables |
| DTO | Transfers data between client and backend |
| Security | Handles authentication and authorization |
| Exception | Handles application exceptions |
| Configuration | Defines application configurations |

---

## 📂 Project Structure

```text
ShoppingCartBackend/
│
├── src/
│   ├── main/
│   │   ├── java/com/build/shopping/
│   │   │
│   │   ├── controller/
│   │   │
│   │   ├── data/
│   │   │
│   │   ├── dto/
│   │   │
│   │   ├── enums/
│   │   │
│   │   ├── exception/
│   │   │
│   │   ├── model/
│   │   │
│   │   ├── repository/
│   │   │
│   │   ├── request/
│   │   │
│   │   ├── response/
│   │   │
│   │   ├── security/
│   │   │      ├──Config
│   │   │      ├──jwt
│   │   │      ├──user   
│   │   │
│   │   ├── service/
│   │   │
│   │   └── ShoppingCartBackendApplication.java
│   │
│   └── resources/
│       └── application.yaml
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

---

## 🗄️ Database Design

The application uses MySQL as its relational database.

### Main Entities

| Entity | Description |
|---|---|
| User | Stores customer and administrator information |
| Role | Defines user permissions |
| Product | Stores product details |
| Cart | Represents a customer's shopping cart |
| CartItem | Represents products added to a cart |
| Order | Stores customer order information |
| OrderItem | Stores individual products belonging to an order |

### Entity Relationships

- User → Cart: One-to-One
- Cart → CartItem: One-to-Many
- CartItem → Product: Many-to-One
- User → Order: One-to-Many
- User → Role: One-to-Many
- Order → OrderItem: One-to-Many
- OrderItem → Product: Many-to-One


These relationships are implemented using JPA annotations.

---

## 🔐 Authentication and Authorization

The application uses Spring Security and JSON Web Tokens (JWT) for authentication.

Authentication flow:

1. User submits email and password.
2. Spring Security authenticates the credentials.
3. The backend generates a JWT after successful authentication.
4. The client stores the token securely.
5. The client sends the token in subsequent requests.

Example Authorization header:

```http
Authorization: Bearer <your-jwt-token>
```

Role-based access control can restrict admin operations such as product management.

---

## 🔗 API Documentation

The backend exposes RESTful endpoints for different application modules.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/login` | Authenticate a user |

### Product APIs

| Method | Endpoint                               | Description        |
|--------|----------------------------------------|--------------------|
| PUT    | `/api/v1/products/add`                 | Add Product        |
| GET    | `/api/v1/products/all`                 | Get all product    |              
| GET    | `/api/v1/products/{id}`                | Get product by ID  |
| GET    | `/api/v1/products/{name}/product`      | Get product by name|
| PUT    | `/api/v1/products/product/{id}/update` | Update a product   |
| DELETE | `/api/v1/products/product/{id}/delete` | Delete a product   |

### Cart APIs

| Method | Endpoint                                     | Description      |
|---|----------------------------------------------|------------------|
| GET | `/api/v1/carts/{id}/my-cart`                 | Get cart by id    |
| POST | `/api/v1/cartItems/item/add`                  | Add item to cart |
| PUT | `/api/v1/cart/{cartId}/item/{itemId}/update` | Update cart item |
| DELETE | `/api/v1/cartItems/{id}`                     | Remove cart item |

### Order APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/orders` | Retrieve orders |
| POST | `/api/v1/orders` | Place an order |
| GET | `/api/v1/orders/{id}` | Get order details |


---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following are installed:

- Java 24
- Maven
- MySQL Server
- IntelliJ IDEA 
- Postman

### 1. Clone the Repository

```bash
git clone https://github.com/S-ourabh17/ShoppingCartBackend.git
```

### 2. Navigate to the Project

```bash
cd ShoppingCartBackend
```

### 3. Configure MySQL

Create the database:

```sql
CREATE DATABASE cart;
```

### 4. Configure application.yaml

Update your database configuration:

```yaml
spring:
  config:
    import: optional:file:.env[.properties]
  datasource:
    url:   ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  servlet:
    multipart:
      max-file-size: 5MB
      max-request-size: 5MB

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        format_sql: false
    database: mysql

api:
  prefix: /api/v1





security:
  jwt:
    secret-key: ${JWT_SECRET}
    expiration: 86400000
```

Set your database credentials using environment variables.

Also configure your JWT secret using an environment variable. Never commit production secrets to GitHub.

### 5. Build the Application

Using Maven:

```bash
mvn clean install
```

Or, on Windows:

```powershell
.\mvnw.cmd clean install
```

### 6. Run the Application

```bash
mvn spring-boot:run
```

The backend will be available at:

```text
http://localhost:8080
```

---

## 🧪 API Testing

Postman is used to test REST API endpoints.

Testing includes:

- User registration and login.
- JWT authentication.
- Product CRUD operations.
- Cart and cart item operations.
- Order creation and retrieval.
- Invalid request validation.
- Unauthorized access.
- Role-based authorization.
- Exception handling and HTTP status codes.



```text
postman/
   E-Commerce.postman_collection.json
```

---

---

## 🔮 Future Improvements

- Dockerize the application and database.
- Add Redis caching for frequently accessed products.
- Integrate payment gateway APIs.
- Add email notifications for order updates.
- Implement automated unit and integration testing.
- Add pagination, sorting, and filtering.
- Introduce Kafka for asynchronous order-processing events.
- Add CI/CD using GitHub Actions.
- Deploy the application to a cloud platform.

---

## 🎯 Learning Outcomes

Through this project, I explored:

- Building RESTful backend applications using Spring Boot.
- Designing relational databases and JPA entity relationships.
- Implementing layered architecture.
- Working with Spring Security and JWT authentication.
- Using DTOs to separate API contracts from persistence models.
- Handling exceptions and validating incoming requests.
- Testing APIs using Postman.
- Managing dependencies and builds using Maven.

---

## 👨‍💻 Author

**Sourabh Sharma**

- GitHub: [Your GitHub Profile](https://github.com/YOUR_USERNAME)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/YOUR_PROFILE/)

---

⭐ If you find this project useful, feel free to explore the repository and provide feedback.

**Built with Java and Spring Boot.**

![image alt] (https://github.com/S-ourabh17/ShoppingCartBackend/blob/e43ebd60035ba3401b6df35978f0ac6464be95af/image_2026-11-08_162440149.png)

