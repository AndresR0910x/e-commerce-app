# E-Commerce Microservices Platform

A production-ready, scalable e-commerce backend built with microservices architecture using Spring Cloud ecosystem. This project demonstrates best practices in distributed systems, including service discovery, centralized configuration, API gateway pattern, asynchronous messaging, and distributed tracing.

[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Docker](https://img.shields.io/badge/Docker-Compose-blue.svg)](https://www.docker.com/)
[![Kafka](https://img.shields.io/badge/Apache%20Kafka-Latest-black.svg)](https://kafka.apache.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Design Patterns](#-design-patterns)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Monitoring & Observability](#-monitoring--observability)
- [Contributing](#-contributing)
- [License](#-license)

## 🏗 Architecture Overview

The system is designed following microservices architecture principles with clear separation of concerns and service boundaries:

![Architecture Diagram](diagrams/architecture-diagram.webp)

### Core Components

- **API Gateway**: Single entry point for all client requests with routing and load balancing
- **Service Discovery (Eureka)**: Dynamic service registration and discovery
- **Config Server**: Centralized configuration management
- **Microservices**:
  - **Customer Service**: User profile and authentication management
  - **Product Service**: Product catalog and inventory
  - **Order Service**: Order processing and management
  - **Payment Service**: Payment processing and transactions
  - **Notification Service**: Asynchronous notifications via Kafka
- **Message Broker (Kafka)**: Event-driven communication between services
- **Distributed Tracing (Zipkin)**: Request tracking across services
- **Security (Keycloak)**: OAuth2/OpenID Connect authentication and authorization

### Network Architecture

- **Public Network**: Exposes API Gateway for external access
- **Private Network**: Internal service communication with isolated databases

## ✨ Key Features

### Scalability & Resilience
- **Horizontal Scaling**: Each microservice can scale independently
- **Circuit Breaker Pattern**: Fault tolerance using Resilience4j
- **Load Balancing**: Client-side load balancing with Spring Cloud LoadBalancer
- **Service Discovery**: Dynamic service registration with Netflix Eureka

### Asynchronous Processing
- **Event-Driven Architecture**: Kafka message broker for async communication
- **Order Confirmation**: Asynchronous order processing workflow
- **Payment Confirmation**: Non-blocking payment notifications
- **Real-time Notifications**: Event-driven notification system

### Security
- **OAuth2 & OpenID Connect**: Industry-standard authentication
- **Keycloak Integration**: Centralized identity and access management
- **JWT Token-based Auth**: Secure stateless authentication
- **API Gateway Security**: Centralized security enforcement

### Observability
- **Distributed Tracing**: End-to-end request tracking with Zipkin
- **Centralized Logging**: Aggregated logs from all services
- **Health Checks**: Spring Boot Actuator endpoints
- **Metrics Collection**: Performance monitoring and analytics

### Database Strategy
- **Database per Service**: Each microservice owns its database
- **Polyglot Persistence**: MongoDB for documents, relational DBs for transactional data
- **Data Consistency**: Eventual consistency with event sourcing patterns

## 🛠 Technology Stack

### Backend Framework
- **Java 17**: Latest LTS version with modern language features
- **Spring Boot 3.x**: Rapid application development
- **Spring Cloud**: Microservices infrastructure
  - Spring Cloud Gateway
  - Spring Cloud Config
  - Spring Cloud Netflix Eureka
  - Spring Cloud OpenFeign
- **Spring Data JPA**: Data access layer
- **Spring Security**: Security framework

### Messaging & Events
- **Apache Kafka**: Distributed event streaming platform
- **Spring Kafka**: Kafka integration for Spring

### Databases
- **MongoDB**: NoSQL database for Customer and Notification services
- **PostgreSQL/MySQL**: Relational databases for Product and Order services (configurable)

### Security
- **Keycloak**: Open-source identity and access management
- **JWT**: JSON Web Tokens for authentication

### DevOps & Infrastructure
- **Docker**: Containerization
- **Docker Compose**: Multi-container orchestration
- **Zipkin**: Distributed tracing system

### Build & Dependencies
- **Maven/Gradle**: Dependency management and build automation
- **Lombok**: Reduce boilerplate code

## 🎯 Design Patterns

This project implements several architectural and design patterns:

### Architectural Patterns
- **Microservices Architecture**: Decomposed into independent, deployable services
- **API Gateway Pattern**: Single entry point with routing and composition
- **Service Registry Pattern**: Dynamic service discovery with Eureka
- **Database per Service**: Each service owns its data store
- **Event-Driven Architecture**: Async communication via Kafka events
- **Saga Pattern**: Distributed transactions management (Order → Payment → Notification)

### Integration Patterns
- **API Composition**: Gateway aggregates data from multiple services
- **Circuit Breaker**: Resilience4j for fault tolerance
- **Service Discovery**: Client-side discovery pattern
- **Externalized Configuration**: Config Server for centralized configuration
- **Health Check**: Actuator endpoints for monitoring

### Communication Patterns
- **Synchronous**: REST APIs with Feign clients
- **Asynchronous**: Event-driven with Kafka pub/sub
- **Request/Response**: Direct HTTP calls for immediate responses
- **Fire and Forget**: Kafka messages for notifications

## 📦 Prerequisites

Before running this project, ensure you have:

- **Java Development Kit (JDK) 17+** - [Download](https://adoptium.net/)
- **Docker & Docker Compose** - [Download](https://www.docker.com/get-started)
- **Maven 3.8+** or **Gradle 7+** - [Maven](https://maven.apache.org/) | [Gradle](https://gradle.org/)
- **Git** - [Download](https://git-scm.com/)
- **Postman** (optional) - For API testing

### System Requirements
- **RAM**: Minimum 8GB (16GB recommended)
- **Disk Space**: At least 10GB free
- **Ports**: Ensure the following ports are available:
  - 8080 (API Gateway)
  - 8761 (Eureka Server)
  - 8888 (Config Server)
  - 9092 (Kafka)
  - 2181 (Zookeeper)
  - 9411 (Zipkin)
  - 8180 (Keycloak)
  - 27017 (MongoDB)
  - 5432/3306 (PostgreSQL/MySQL)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/ecommerce-microservices.git
cd ecommerce-microservices
```

### 2. Configure Environment Variables

Create a `.env` file in the root directory:

```env
# Database Configurations
MONGO_USERNAME=admin
MONGO_PASSWORD=admin123
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=postgres123

# Kafka Configuration
KAFKA_BOOTSTRAP_SERVERS=localhost:9092

# Keycloak Configuration
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin123

# Zipkin Configuration
ZIPKIN_BASE_URL=http://localhost:9411
```

### 3. Start Infrastructure Services

```bash
# Start all infrastructure services (Kafka, MongoDB, Zipkin, Keycloak, etc.)
docker-compose up -d
```

Wait for all services to be healthy:

```bash
docker-compose ps
```

### 4. Build All Microservices

```bash
# Using Maven
mvn clean install -DskipTests

# Or using Gradle
./gradlew build -x test
```

### 5. Start Services in Order

**Important**: Start services in the following sequence:

```bash
# 1. Config Server (port 8888)
cd config-server
mvn spring-boot:run

# 2. Eureka Server (port 8761)
cd ../eureka-server
mvn spring-boot:run

# 3. API Gateway (port 8080)
cd ../api-gateway
mvn spring-boot:run

# 4. Microservices (can start in parallel)
cd ../customer-service
mvn spring-boot:run

cd ../product-service
mvn spring-boot:run

cd ../order-service
mvn spring-boot:run

cd ../payment-service
mvn spring-boot:run

cd ../notification-service
mvn spring-boot:run
```

### 6. Verify Services

- **Eureka Dashboard**: http://localhost:8761
- **Zipkin UI**: http://localhost:9411
- **Keycloak Admin**: http://localhost:8180 (admin/admin123)
- **API Gateway**: http://localhost:8080

### Quick Start with Docker (Alternative)

```bash
# Build and start everything
docker-compose up --build

# Stop all services
docker-compose down

# Remove all data volumes
docker-compose down -v
```

## 📁 Project Structure

```
ecommerce-microservices/
├── api-gateway/                 # Spring Cloud Gateway
│   ├── src/
│   └── pom.xml
├── config-server/               # Centralized Configuration
│   ├── src/
│   └── pom.xml
├── eureka-server/               # Service Discovery
│   ├── src/
│   └── pom.xml
├── customer-service/            # Customer Management
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/ecommerce/customer/
│   │   │   │       ├── controller/
│   │   │   │       ├── service/
│   │   │   │       ├── repository/
│   │   │   │       ├── model/
│   │   │   │       ├── dto/
│   │   │   │       └── config/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
├── product-service/             # Product Catalog
│   ├── src/
│   └── pom.xml
├── order-service/               # Order Management
│   ├── src/
│   └── pom.xml
├── payment-service/             # Payment Processing
│   ├── src/
│   └── pom.xml
├── notification-service/        # Async Notifications
│   ├── src/
│   └── pom.xml
├── docker-compose.yml           # Infrastructure orchestration
├── .env                         # Environment variables
├── docs/                        # Documentation
│   ├── architecture-diagram.png
│   ├── api/                     # API documentation
│   └── setup/                   # Setup guides
└── README.md
```

## 📚 API Documentation

### Base URL

```
http://localhost:8080
```

### Customer Service

#### Create Customer
```http
POST /customers
Content-Type: application/json
Authorization: Bearer {token}

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phone": "+1234567890"
}
```

#### Get Customer by ID
```http
GET /customers/{customerId}
Authorization: Bearer {token}
```

### Product Service

#### Get All Products
```http
GET /products?page=0&size=10
Authorization: Bearer {token}
```

#### Create Product
```http
POST /products
Content-Type: application/json
Authorization: Bearer {token}

{
  "name": "Laptop",
  "description": "High-performance laptop",
  "price": 999.99,
  "stock": 50
}
```

### Order Service

#### Create Order
```http
POST /orders
Content-Type: application/json
Authorization: Bearer {token}

{
  "customerId": "customer-123",
  "items": [
    {
      "productId": "product-456",
      "quantity": 2,
      "price": 999.99
    }
  ],
  "totalAmount": 1999.98
}
```

#### Get Order Status
```http
GET /orders/{orderId}
Authorization: Bearer {token}
```

### Payment Service

#### Process Payment
```http
POST /payments
Content-Type: application/json
Authorization: Bearer {token}

{
  "orderId": "order-789",
  "amount": 1999.98,
  "paymentMethod": "CREDIT_CARD",
  "cardDetails": {
    "cardNumber": "4111111111111111",
    "expiryDate": "12/25",
    "cvv": "123"
  }
}
```

### Event Flow

**Order Creation Flow:**
1. Client → API Gateway → Order Service (Create Order)
2. Order Service → Kafka → Payment Service (Payment Request)
3. Payment Service → Kafka → Notification Service (Payment Confirmation)
4. Notification Service → Kafka → Customer (Email/SMS Notification)

## 📊 Monitoring & Observability

### Zipkin Distributed Tracing

Access Zipkin UI at http://localhost:9411 to:
- Trace requests across microservices
- Identify performance bottlenecks
- Analyze service dependencies
- Debug distributed transactions

### Eureka Service Registry

Access Eureka Dashboard at http://localhost:8761 to:
- View registered services
- Monitor service health
- Check instance status

### Health Checks

Each service exposes actuator endpoints:

```bash
# Health check
curl http://localhost:{service-port}/actuator/health

# Service info
curl http://localhost:{service-port}/actuator/info

# Metrics
curl http://localhost:{service-port}/actuator/metrics
```

## 🔐 Security Configuration

### Keycloak Setup

1. Access Keycloak Admin Console: http://localhost:8180
2. Login with admin credentials
3. Create a new realm: `ecommerce`
4. Create client: `ecommerce-client`
5. Configure client settings:
   - Access Type: `confidential`
   - Valid Redirect URIs: `http://localhost:8080/*`
6. Create roles and users as needed

### Obtaining Access Token

```bash
curl -X POST 'http://localhost:8180/realms/ecommerce/protocol/openid-connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=password' \
  -d 'client_id=ecommerce-client' \
  -d 'client_secret={your-client-secret}' \
  -d 'username={username}' \
  -d 'password={password}'
```

## 🧪 Testing

### Run Unit Tests

```bash
mvn test
```

### Run Integration Tests

```bash
mvn verify
```

### Load Testing

Use tools like Apache JMeter or Gatling for load testing:

```bash
# Example with Apache Bench
ab -n 1000 -c 10 http://localhost:8080/products
```

## 🐛 Troubleshooting

### Services Not Registering with Eureka

**Problem**: Microservices don't appear in Eureka dashboard

**Solution**:
- Ensure Eureka Server is running and accessible
- Check `application.yml` for correct Eureka URL
- Verify network connectivity between services

### Kafka Connection Issues

**Problem**: Services can't connect to Kafka

**Solution**:
```bash
# Check Kafka is running
docker-compose ps kafka

# Restart Kafka
docker-compose restart kafka

# Check logs
docker-compose logs kafka
```

### Database Connection Errors

**Problem**: Service can't connect to database

**Solution**:
- Verify database containers are running
- Check credentials in `.env` file
- Ensure ports are not blocked by firewall

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards

- Follow Java coding conventions
- Write unit tests for new features
- Update documentation as needed
- Use meaningful commit messages

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Your Name** - *Initial work* - [YourGitHub](https://github.com/yourusername)

## 🙏 Acknowledgments

- Spring Cloud team for excellent microservices tools
- Netflix OSS for Eureka
- Apache Kafka for event streaming
- Keycloak for identity management
- All contributors and supporters

## 📞 Contact

For questions or support, please reach out:

- Email: your.email@example.com
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)
- GitHub Issues: [Create an issue](https://github.com/yourusername/ecommerce-microservices/issues)

---

⭐ If you find this project useful, please consider giving it a star!