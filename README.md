# Subscriber Loan Management System (SLMS)

## Project Overview

The Subscriber Loan Management System (SLMS) is a backend application
developed using Spring Boot to manage subscribers, loans, payments, and
loan recovery workflows.

This project was implemented as part of an internship program to gain
practical experience in backend development, RESTful API design,
database integration, and layered architecture implementation.

------------------------------------------------------------------------

## Objectives

-   Strengthen understanding of Spring Boot fundamentals
-   Design and implement RESTful APIs following best practices
-   Work with relational databases using Spring Data JPA
-   Implement validation, exception handling, and logging
-   Apply clean code principles and layered architecture

------------------------------------------------------------------------

## Technology Stack

-   Java 17+
-   Spring Boot
-   Spring Web (REST APIs)
-   Spring Data JPA
-   Postgress
-   Maven
-   Lombok

------------------------------------------------------------------------

## System Architecture

The application follows a standard layered architecture:

Controller → Service → Repository → Database

-   Controller Layer: Handles HTTP requests and responses
-   Service Layer: Contains business logic
-   Repository Layer: Manages database operations
-   Entity Layer: Maps application objects to database tables

This structure ensures separation of concerns, maintainability, and
scalability.

------------------------------------------------------------------------

## Core Functionalities

### 1. Subscriber Management

-   Create a subscriber
-   View subscriber details
-   List all subscribers

### 2. Loan Management

-   Create a loan for a subscriber
-   View loan details
-   View active loans
-   Calculate outstanding loan balance

### 3. Payment Management

-   Record a loan payment
-   View payments per loan
-   Automatically update outstanding balance after payment

### 4. Loan Recovery

-   Automatically mark loan as Fully Recovered when outstanding amount
    reaches zero

------------------------------------------------------------------------

## Entity Models

### Subscriber

-   id
-   msisdn
-   name
-   status

### Loan

-   id
-   subscriber_id
-   loan_amount
-   outstanding_amount
-   status
-   created_date

### Payment

-   id
-   loan_id
-   amount
-   payment_date

------------------------------------------------------------------------

## API Design

-   RESTful API conventions
-   JSON request and response format
-   Proper HTTP status codes (200, 201, 400, 404, 500)
-   Clear and consistent endpoint naming

### Sample Endpoints

POST /api/subscribers\
GET /api/subscribers\
GET /api/subscribers/{id}

POST /api/loans\
GET /api/loans/{id}\
GET /api/loans/active

POST /api/payments\
GET /api/payments/loan/{loanId}

------------------------------------------------------------------------

## Non-Functional Requirements

-   Input validation using annotations
-   Global exception handling
-   Meaningful logging
-   Clean and readable code
-   Compliance with REST naming conventions

------------------------------------------------
