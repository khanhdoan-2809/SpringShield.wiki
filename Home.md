# Architecture Overview
##  API Gateway (Spring Cloud Gateway)
* Validates JWT before forwarding requests.
* Routes requests to appropriate microservices
## Authentication Service
* Handles user registration, login, JWT generation, and token refresh.
* Stores user credentials and roles in SQL Server.
## Redis (JWT Token Caching & Blacklisting)
* Caches JWTs to reduce database lookups.
* Stores blacklisted JWTs (e.g., after logout).
## Microservices (User)
* Each service is stateless and secured using JWT.
* Enforces role-based authorization at endpoint level.
## Database (SQL Server)
* Stores users, roles, and permissions.
