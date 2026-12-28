<div align="center">

# Hi, I'm Joan Acevedo 👋

**Systems Engineer · Full Stack Developer (Backend-Focused)**

I design and build microservices architectures, REST APIs, and event-driven systems with **Java & Spring Boot**, integrated with **React** frontends and backed by automated testing and observability.

🌐 **Español?** [Leer esta página en español](README.md)

</div>

---

### 🚀 About Me

- 🎓 **Systems Engineering** — Escuela Colombiana de Ingeniería Julio Garavito (2026).
- 💻 Experience building **Full Stack** microservices platforms (**Java + Spring Boot + React**) and integrating external systems.
- 📊 Background in **data management and analytics** at **Ecopetrol S.A.** (Power BI, SQL, SAP), focused on data quality and standardization.
- 🤖 I leverage **AI-assisted development tools** (Claude Code, MCPs, and automated invariant checks) to speed up delivery without compromising code quality.
- 🗣️ Languages: **Spanish** (native) · **English**.

---

### 🛠️ Tech Stack

**Backend & Architecture**  
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-222222?style=flat-square)
![REST APIs](https://img.shields.io/badge/REST_APIs-005571?style=flat-square)

**Frontend**  
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Databases & Analytics**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

**DevOps, Testing & Observability**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

### 📌 Featured Project

#### ⚡ [OrderFlow](https://github.com/Joan-Acevedo/Orderflow) — *Event-Driven Order Processing Backend*
> Distributed system with 4 microservices in **Java 21 + Spring Boot 3.5** coordinated via **RabbitMQ 4.3** and **PostgreSQL 17**.

- **Messaging reliability:** **Transactional Outbox** pattern (`FOR UPDATE SKIP LOCKED`), idempotent consumers, retry stages, DLQ, and circuit breaker (Resilience4j).
- **Distributed consistency:** **Choreographed Saga** with automatic compensation and JSON Schema contract validation.
- **Observability & quality:** distributed tracing with OpenTelemetry + Jaeger, Prometheus/Grafana metrics, ArchUnit architecture rules, and **chaos tests** in CI using Testcontainers.
