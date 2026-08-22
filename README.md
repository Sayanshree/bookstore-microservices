# Order Management & Fulfillment Platform

A microservices-based BookStore application built with Spring Boot, Spring Cloud, PostgreSQL, RabbitMQ, and Keycloak. The system demonstrates service separation, asynchronous event-driven communication, API gateway routing, and OAuth2-based authentication.

> This project was developed and adapted while studying the Spring Boot Microservices architecture demonstrated in the SivaLabs course.

## Overview

The application models an online bookstore where customers can:

- Browse the product catalog
- Place book orders
- View order details
- Authenticate through a centralized identity provider
- Trigger asynchronous notifications after an order is placed

The system separates business capabilities into independent services so that catalog management, order processing, notifications, and API access can evolve independently.

## Architecture

```text
                         ┌─────────────────────┐
                         │   BookStore Web App  │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │     API Gateway     │
                         │  Spring Cloud       │
                         │      Gateway        │
                         └──────┬───────┬──────┘
                                │       │
                    ┌───────────┘       └───────────┐
                    ▼                               ▼
          ┌──────────────────┐             ┌──────────────────┐
          │ Catalog Service   │             │  Order Service   │
          │                  │             │                  │
          │ Spring Boot      │             │ Spring Boot      │
          │ Spring Data JPA  │             │ Spring Security  │
          └────────┬─────────┘             └────────┬─────────┘
                   │                                │
                   ▼                                │
          ┌──────────────────┐                      │
          │   PostgreSQL     │                      │
          └──────────────────┘                      │
                                                    │
                                                    ▼
                                           ┌─────────────────┐
                                           │    RabbitMQ     │
                                           └────────┬────────┘
                                                    │
                                                    ▼
                                           ┌─────────────────┐
                                           │ Notification    │
                                           │    Service      │
                                           └─────────────────┘

                         ┌─────────────────────┐
                         │      Keycloak       │
                         │   OAuth2 / OIDC     │
                         └─────────────────────┘
