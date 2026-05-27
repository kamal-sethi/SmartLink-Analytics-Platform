# SmartLink Analytics Platform

SmartLink Analytics Platform is a full-stack URL shortening and analytics system built using Spring Boot, React, and MySQL. The platform enables users to create and manage shortened URLs with secure authentication, real-time analytics, custom redirects, and scalable backend architecture.

This project focuses on real-world backend engineering concepts including JWT authentication, Spring Security, layered architecture, analytics tracking, Dockerized deployment, and frontend-backend integration.

---

# 🚀 Features

- Secure JWT Authentication & Authorization
- Google OAuth2 Login Integration
- URL Shortening & Custom Redirects
- User Dashboard & Analytics Tracking
- Public & Private Route Protection
- URL Click Analytics & Statistics
- Custom Subdomain Routing
- Responsive React Frontend
- Dockerized Application Setup
- Production-Ready Spring Boot Backend

---

# 🛠 Tech Stack

## Backend
- Java
- Spring Boot
- Spring Security
- JWT Authentication
- OAuth2
- Hibernate / JPA
- MySQL

## Frontend
- React.js
- Tailwind CSS
- React Router DOM
- Axios

## DevOps & Deployment
- Docker
- Cloud Database
- Vercel / Server Deployment

---

# 🏗 Architecture

The backend follows a layered architecture pattern:

Controller → Service → Repository → Database

### Project Structure

```text
src/main/java
├── controller
├── service
├── repository
├── model
├── security
├── dto
└── config