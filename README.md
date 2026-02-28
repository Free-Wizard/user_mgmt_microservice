# User Management Service

A Spring Boot microservice for managing users, built with a layered architecture and packaged for containerized deployment.

## Overview

This project provides a REST API for basic user management operations. It is intended as a learning and demonstration service for clean API design, persistence with Spring Data JPA, and deployment readiness.

## Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- Maven

## API

- `GET /users`
- `GET /users/{id}`
- `POST /users`
- `DELETE /users/{id}`
- `GET /actuator/health`
