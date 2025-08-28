# Microservices-based Employee Management System

A microservices project built with **Spring Boot** and **Spring Cloud**, demonstrating service discovery, centralized configuration, API gateway, messaging, distributed tracing, and resilience patterns.

## 🚀 Features
- **Employee Service** – Manage employee details.  
- **Department Service** – Manage department details.  
- **API Gateway** – Single entry point to all services.  
- **Config Server** – Centralized configuration management.  
- **Service Discovery (Eureka)** – Register and discover services dynamically.  
- **RabbitMQ** – Message broker for communication.  
- **Zipkin** – Distributed tracing for monitoring service calls.  
- **Resilience4j** – Circuit breaker and retry mechanisms for fault tolerance.  

## 🛠 Tech Stack
- **Backend:** Spring Boot, Spring Cloud (Eureka, Config Server, Gateway)  
- **Messaging:** RabbitMQ  
- **Observability:** Zipkin  
- **Resilience:** Resilience4j  
- **Containerization:** Docker  
- **Database:** MySQL  

## ⚙️ Setup & Run
1. Clone the repository:
   ``
   git clone https://github.com/Prarthana-Weerasinghe/configuration-server-repo
   ``

2. Start **Config Server** and **Eureka Server**.
3. Run individual microservices (Employee, Department, API Gateway).
4. Start RabbitMQ (via Docker recommended):

   ```
   docker run -d --hostname my-rabbit --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
   ```
5. Start Zipkin (via Docker):

   ```
   docker run -d -p 9411:9411 openzipkin/zipkin
   ```
6. Access services:

   * Eureka Dashboard → `http://localhost:8761`
   * API Gateway → `http://localhost:9191`
   * Zipkin → `http://localhost:9411`

## 📌 Endpoints (via API Gateway)

* **Employee Service:**
  `GET http://localhost:9191/api/employee/{id}`
* **Department Service:**
  `GET http://localhost:9191/api/department/{code}`

---

💡 *This project was built to learn and demonstrate microservices architecture with Spring Cloud ecosystem.*

