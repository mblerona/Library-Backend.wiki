# Overview

In this lab, the existing Library Backend API was extended with JWT-based authentication and authorization, and a complete React frontend application was developed to interact with the secured API.

The goal was to:
* Secure the backend using JWT
* Identify users only through tokens
* Build a frontend that communicates with the API
* Implement routing, data fetching, and UI components
#  Backend – Authentication & Authorization
## JWT Authentication

Authentication is implemented using JSON Web Tokens (JWT).

### Flow:

User sends credentials (username, password) to:

POST /api/user/login
Backend validates credentials
If valid → generates JWT token containing:
username (sub)
roles
expiration time

Token is returned to the frontend:

{
  "token": "..."
}
JwtFilter

A custom JwtFilter is used to secure requests:

* Intercepts every incoming request
* Reads Authorization header
* Extracts and validates the token
* Extracts username from token
* Loads user from database
* Sets authentication in SecurityContext
* SecurityContext

After successful validation:

SecurityContextHolder.getContext().setAuthentication(...)

This allows controllers to access the authenticated user.

# User Identification (Lab Requirement)

Users are NOT passed as parameters anymore.

Instead, they are accessed using:

@AuthenticationPrincipal User user

### This ensures that:

* The user is always verified
* No manual or insecure user passing is needed
* Authorization

Access control is implemented using roles:

* ROLE_USER → read operations
* ROLE_ADMINISTRATOR → write operations

Examples:

* /api/books → accessible to users
* /api/books/add → only admin


# Backend–Frontend Integration

* The backend is designed as a REST API and is fully decoupled from the frontend. Communication is performed through HTTP requests using JSON.
* The frontend sends requests to endpoints (e.g., /api/books, /api/authors, /api/user/login) using Axios, while the backend responds with structured DTOs. 
* For secured endpoints, the frontend includes the JWT token in the Authorization header. The backend validates this token using a JwtFilter, extracts the authenticated user, and processes the request accordingly. 
* This approach ensures a clear separation of concerns, where the backend handles data processing and security, while the frontend manages user interaction and navigation.