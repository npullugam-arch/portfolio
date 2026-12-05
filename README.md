# NANDA KISHORE
### BUILDING IDEAS INTO DIGITAL EXPERIENCES.

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-LIVE-111111?style=for-the-badge)](https://nandakishore.info/)
[![Java](https://img.shields.io/badge/JAVA-21-orange?style=for-the-badge&logo=openjdk)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/SPRING_BOOT-3.5.4-6DB33F?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![Three.js](https://img.shields.io/badge/THREE.JS-3D-black?style=for-the-badge&logo=threedotjs)](https://threejs.org/)

> A portfolio should be more than a collection of projects. It should be an experience.

**Welcome to my digital space.**

This repository contains the source code for my personal developer portfolio — an interactive web experience designed to showcase my work, technical interests, projects, and journey as a developer.

🌐 **[EXPLORE MY PORTFOLIO](https://nandakishore.info/)**

💻 **[VIEW SOURCE CODE](https://github.com/npullugam-arch/portfolio)**

---

## 01 — THE VISION

### Not just another portfolio. A digital identity.

I wanted to build something beyond a traditional developer portfolio.

The idea was to combine creative frontend experiences with a structured backend system, creating a portfolio that feels interactive while remaining manageable and scalable.

The project brings together:

- An immersive 3D frontend experience.
- A database-driven portfolio content system.
- A Spring Boot backend.
- An administrative content management system.
- Interactive animations and visual storytelling.

The result is a personal digital space where technology meets creativity.

---

## 02 — WHAT'S INSIDE

| Experience | Description |
|---|---|
| 🎨 Creative Interface | A visually engaging portfolio experience |
| 🌐 3D Web Experience | Interactive 3D elements powered by Three.js and WebGL |
| ✨ Motion & Animation | Smooth visual effects using GSAP |
| 🗂️ Portfolio CMS | Database-driven portfolio content management |
| ⚙️ Backend System | Spring Boot application architecture |
| 🔐 Admin Management | Administrative functionality for portfolio content |
| 📱 Web Experience | A public-facing portfolio website |

---

## 03 — TECHNOLOGY STACK

### The tools behind the experience.

**Backend Engineering**

- Java 21
- Spring Boot 3.5.4
- Spring MVC
- Spring Data JPA
- Spring Security
- Thymeleaf
- PostgreSQL

**Frontend & Creative Development**

- Vue.js
- Three.js
- GSAP
- WebGL
- JavaScript
- HTML5
- CSS3

**Development & Build Tools**

- Maven
- npm
- Docker

---

## 04 — SYSTEM ARCHITECTURE

The project combines a creative frontend with a database-driven backend.

```text
             VISITOR
                |
                v
       PUBLIC PORTFOLIO
                |
                v
      INTERACTIVE FRONTEND
         Vue / Three.js
          GSAP / WebGL
                |
                v
        SPRING BOOT
          BACKEND
                |
         +------+------+
         |             |
         v             v
    SPRING DATA     SPRING
       JPA          SECURITY
         |             |
         v             v
      DATABASE    ADMIN ACCESS
         |
         v
    PORTFOLIO CMS
```

---

## 05 — RUN IT LOCALLY

Want to explore the project or run it on your machine?

### Requirements

- Java 21
- Node.js
- npm
- Maven
- Git
- PostgreSQL (if using the PostgreSQL configuration)

### Step 1: Clone the repository

```bash
git clone https://github.com/npullugam-arch/portfolio.git
```

### Step 2: Open the project

```bash
cd portfolio
```

### Step 3: Build the frontend

```bash
cd frontend
npm install
npm run build
```

### Step 4: Return to the root directory

```bash
cd ..
```

### Step 5: Start the Spring Boot application

```bash
mvn spring-boot:run
```

### Step 6: Open the application

```text
http://localhost:8080/
```

The frontend build is placed inside the Spring Boot static resources directory and served by the backend.

---

## 06 — PROJECT STRUCTURE

```text
portfolio/
│
├── frontend/
│   └── Creative frontend application
│
├── frontend-custom-backup/
│   └── Frontend backup
│
├── reference-portfolio/
│   └── Reference materials
│
├── src/
│   └── Spring Boot application
│
├── .mvn/
│   └── Maven wrapper
│
├── Dockerfile
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

---

## 07 — DESIGN PHILOSOPHY

### Less ordinary. More memorable.

The portfolio is built around three ideas:

**01. Experience over presentation**

Make exploring the portfolio engaging rather than simply displaying information.

**02. Creativity meets engineering**

Combine interactive visual technologies with a structured backend.

**03. Content that can evolve**

Use a database-driven CMS approach to manage portfolio content without relying entirely on static page updates.

---

## 08 — WHAT'S NEXT?

A portfolio is never really finished.

Ideas for future improvements include:

- More interactive 3D experiences.
- Enhanced mobile interactions.
- Improved portfolio content management.
- Additional project showcases.
- Performance and accessibility improvements.
- New creative animations and transitions.

---

## 09 — ABOUT THE DEVELOPER

### Nanda Kishore

**Software Developer | Full-Stack Developer | AI Enthusiast**

I'm a B.Tech student passionate about turning ideas into real-world software applications.

I enjoy working across backend development, frontend experiences, AI integrations, and automation.

My approach is simple:

**Think. Build. Deploy. Repeat.**

🌐 Portfolio: [nandakishore.info](https://nandakishore.info/)

💻 GitHub: [npullugam-arch](https://github.com/npullugam-arch)

---

## 10 — LET'S CONNECT

Have an interesting idea, collaboration opportunity, or project in mind?

Let's connect and build something meaningful.

**[VISIT MY PORTFOLIO](https://nandakishore.info/)**

---

## ATTRIBUTION & LICENSE

The public 3D frontend is based on [David Heckhoff's portfolio-2025](https://github.com/DavidHeckhoff/portfolio-2025).

The original project has a custom license that permits personal and educational use with attribution. Commercial use requires written permission from the original author.

The original license is included in the `frontend/LICENSE` file. Please review it before reusing or redistributing the frontend.

---

<p align="center">

**NANDA KISHORE**

*Think. Build. Deploy. Repeat.*

[Portfolio](https://nandakishore.info/) · [GitHub](https://github.com/npullugam-arch)

</p>
