#  Overview

In this lab, a Spring Boot REST API for managing a library book rental system was developed. The application follows a layered architecture and uses PostgreSQL with Flyway for database migrations.

# ⚙️ Implemented Features
##  Book Management
* Add new book
* Update existing book
* Delete book (only if in BAD condition)
* Mark book as rented (decrease available copies)
##  Data Model
## Book
id
createdAt / updatedAt
name
category (enum)
state (GOOD / BAD)
availableCopies
author (relation)
## Author
id, name, surname
country (relation)
## Country
id, name, continent
# 🏗️ Architecture

## The application follows a layered structure:

* Controller layer (REST endpoints)
* Service layer (business logic)
* Repository layer (data access)
* DTO layer (data transfer & validation)
# 🗃️ Database & Migrations
* PostgreSQL database
* Flyway used for versioned migrations
* Initial data seeded (countries, authors, books)
# 🛡️ Validation & Error Handling
* DTO validation for incoming requests
* Global exception handler implemented for consistent error responses
# 📑 API Documentation
Swagger UI used to test and visualize endpoints
