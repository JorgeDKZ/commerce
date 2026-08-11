# Commerce

## Introduction

**Commerce** is a personal project built with Spring Boot using a microservice architecture.

Currently, only the backend is implemented.

## Services

- **MySQL**
  - Host: localhost
  - Port: 3306

- **Configuration**
  - Host: localhost
  - Port: 8888
  - Microservice name: microservice-config

- **Eureka**
  - Host: localhost
  - Port: 8761
  - Microservice name: microservice-eureka

- **Gateway**
  - Host: localhost
  - Port: 8080
  - Microservice name: microservice-gateway

- **Client**
  - Host: localhost
  - Port: 8090
  - Microservice name: microservice-client
  - MySQL database: microservice-clients

- **Product**
  - Host: localhost
  - Port: 8091
  - Microservice name: microservice-product
  - MySQL database: microservice-products

- **Order**
  - Host: localhost
  - Port: 8092
  - Microservice name: microservice-orderservice
  - MySQL database: microservice-orderservices

## Endpoints

**Clients**

- `POST localhost:8090/api/clients/create` — Create a new client
- `GET localhost:8090/api/clients/all` — Get all clients
- `GET localhost:8090/api/clients/search/{id}` — Get a specific client

**Products**

- `POST localhost:8091/api/products/create` — Create a new product
- `GET localhost:8091/api/products/all` — Get all products
- `GET localhost:8091/api/products/search/{id}` — Get a specific product
- `PUT localhost:8091/api/products/update/{id}` — Update a specific product

**Orders**

- `POST localhost:8092/api/orders/create` — Create a new order
- `GET localhost:8092/api/orders/all` — Get all orders
- `GET localhost:8092/api/orders/search/{id}` — Get a specific order
- `GET localhost:8092/api/orders/user/{id}` — Get all orders for a specific user

## About

This is my first project using Spring Boot with a microservice architecture.
