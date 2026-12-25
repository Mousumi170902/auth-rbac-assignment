<img src=".github/banner.svg" alt="Auth & RBAC: JWT login with role-based access control" width="100%"/>

# Auth & RBAC – JWT Authentication with Role-Based Access

A full-stack login system with role-based access control (RBAC). Users register and log in, receive a JWT, and see only the content their role allows.

![Java](https://img.shields.io/badge/Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

## Features

- Register and log in with email and password (passwords are hashed)
- Stateless JWT authentication through a custom Spring Security filter
- Two roles, `USER` and `ADMIN`, created automatically on first start
- Endpoints protected by role with `@PreAuthorize`
- Swagger / OpenAPI documentation
- React + TypeScript front end with an auth context, Axios client, form validation (React Hook Form + Zod) and protected routes

## API

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public, returns a JWT |
| GET | `/api/public/content` | Public |
| GET | `/api/user/content` | `USER` role |
| GET | `/api/admin/content` | `ADMIN` role |

Send the token as `Authorization: Bearer <token>`.

## Project structure

```
bot-makers/
├── backend/    Spring Boot API (controllers, security, JWT, JPA entities)
└── frontend/   React + TypeScript + Vite + Tailwind
```

## Run locally

**Backend** (Java 17, Maven, MySQL on port 3307 with a database named `auth_rbac_db`):

```bash
cd bot-makers/backend
export DB_USERNAME=root
export DB_PASSWORD=your-mysql-password
export JWT_SECRET=a-long-random-string-of-at-least-32-characters   # optional for local runs
mvn spring-boot:run
```

API: http://localhost:8080 · Swagger UI: http://localhost:8080/swagger-ui.html

**Frontend** (Node.js 18+):

```bash
cd bot-makers/frontend
npm install
npm run dev
```

App: http://localhost:5173
