# Spring Cloud Service Registry

A Service Discovery Server built using Spring Boot and Netflix Eureka Server.

## Overview

The Service Registry helps microservices discover and communicate with each other without requiring hardcoded service URLs.

## Features

- Eureka Server configuration
- Microservice registration and discovery
- Centralized service registry
- Service instance monitoring through Eureka Dashboard

## Technologies Used

- Java
- Spring Boot
- Spring Cloud Netflix Eureka Server
- Maven

## Configuration

The Eureka Server runs on port `8761` (if configured accordingly).

## How to Run

1. Clone the repository.
2. Open the project in IntelliJ IDEA.
3. Configure the application properties.
4. Run the main Spring Boot application.
5. Open `http://localhost:8761` to access the Eureka Dashboard.

## Purpose

This project provides service discovery infrastructure for a Spring Boot microservices architecture.
