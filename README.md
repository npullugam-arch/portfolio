# Nanda Kishore — Developer Portfolio

A personal portfolio combining a Spring Boot content management backend with a Vue, Three.js, and GSAP frontend.

[Website](https://nandakishore.info/)

## Features and scope

- Interactive 3D portfolio frontend.
- Database-backed portfolio content and admin management.
- Spring Security, JPA persistence, and Thymeleaf support.
- A creative frontend adapted from David Heckhoff's portfolio-2025, with attribution below.

## Stack

Java 21, Spring Boot 3.5.4, PostgreSQL, Vue 3, TypeScript, Three.js, GSAP, Vite, Maven, and Docker.

## Run locally

Install Java 21, Maven, Node.js, and npm. Provide a development PostgreSQL database. Review `src/main/resources/application.properties` and supply your own datasource and admin values through environment overrides or an untracked external configuration file.

Standard datasource overrides are `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD`. Review `portfolio.admin.*` settings before enabling the admin interface.

```bash
cd frontend
npm ci
npm run build
cd ..
./mvnw spring-boot:run
```

Use `./mvnw.cmd` on Windows. The frontend build writes into `src/main/resources/static/portfolio/`, as configured in `frontend/vite.config.ts`. The Spring Boot server defaults to http://localhost:8080; review the configured server port and routing.

For frontend development, run `npm run dev` inside `frontend/`. The Vite configuration uses port 3000 and a `/portfolio/` base path.

## Build and checks

```bash
cd frontend
npm run typecheck
npm run build
cd ..
./mvnw test
./mvnw package
```

Backend integration behavior depends on database and application configuration.

## Source layout

| Path | Responsibility |
|---|---|
| `frontend/` | Vue/Three.js application and frontend license |
| `src/` | Spring Boot application, templates, and static assets |
| `frontend-custom-backup/` | Previous frontend copy |
| `reference-portfolio/` | Reference materials |
| `Dockerfile` | Container build |

## Attribution and license

The public 3D frontend is based on [David Heckhoff's portfolio-2025](https://github.com/DavidHeckhoff/portfolio-2025).

The original project has a custom license permitting personal and educational use with attribution. Commercial use requires written permission from the original author. The original license is included in `frontend/LICENSE`; review it before reusing or redistributing the frontend. This README does not relicense the original work.
