# Microservices Architecture Project

A microservices-based banking application built with Spring Boot,
demonstrating modern cloud-native development patterns with full observability stack.

## 🏗️ Architecture Overview

This project implements a banking system with the following microservices:

- **Accounts Service** - Manages customer accounts
- **Cards Service** - Handles credit/debit card operations  
- **Loans Service** - Manages loan applications and processing
- **Gateway Server** - API Gateway for routing and security
- **Config Server** - Centralized configuration management
- **Eureka Server** - Service discovery and registration
- **Message Service** - Event-driven communication

## 🚀 Technology Stack

### Core Technologies
- **Java 21** - Latest Java LTS version
- **Spring Boot 4.0.0** - Modern Spring framework
- **Spring Cloud 2025.1.0** - Microservices patterns
- **Maven** - Build and dependency management

### Infrastructure & Observability
- **Docker & Docker Compose** - Containerization
- **Kafka** - Event streaming and messaging
- **Keycloak** - Identity and access management
- **Prometheus** - Metrics collection
- **Grafana** - Visualization and dashboards
- **Loki** - Log aggregation
- **Tempo** - Distributed tracing
- **Alloy** - OpenTelemetry collector

### Database
- **H2** - In-memory database for development

## 📁 Project Structure

```
microservices/
├── accounts/          # Accounts microservice
├── cards/             # Cards microservice  
├── loans/             # Loans microservice
├── message/           # Message microservice
├── configserver/      # Configuration server
├── eurekaserver/      # Service discovery
├── gatewayserver/     # API Gateway
├── docker-compose/    # Docker configurations
│   ├── default/       # Development environment
│   ├── prod/          # Production environment
│   ├── qa/            # QA environment
│   └── observability/ # Monitoring stack configs
└── README.md
```
