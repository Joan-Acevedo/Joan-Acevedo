<div align="center">

# Hola, soy Joan Acevedo 👋

**Ingeniero de Sistemas · Desarrollador Full Stack con énfasis en Backend**

Diseño e implemento arquitecturas de microservicios, APIs REST y sistemas orientados a eventos con **Java & Spring Boot**, integrados con interfaces en **React** y respaldados por pruebas automatizadas y observabilidad.

🌐 **English?** [Read this page in English](README.en.md)

</div>

---

### 🚀 Sobre mí

- 🎓 **Ingeniero de Sistemas** — Escuela Colombiana de Ingeniería Julio Garavito (2026).
- 💻 Experiencia desarrollando plataformas **Full Stack** basadas en microservicios (**Java + Spring Boot + React**) e integraciones entre sistemas.
- 📊 Experiencia previa en **gestión y análisis de datos** en **Ecopetrol S.A.** (Power BI, SQL, SAP), enfocada en calidad, estandarización y toma de decisiones.
- 🤖 Uso **herramientas de IA aplicadas al desarrollo** (Claude Code, MCPs y flujos con invariantes automatizadas) para acelerar la entrega sin sacrificar calidad de código.
- 🗣️ Idiomas: **Español** (nativo) · **Inglés**.

---

### 🛠️ Stack Tecnológico

**Backend & Arquitectura**  
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservicios-222222?style=flat-square)
![REST APIs](https://img.shields.io/badge/APIs_REST-005571?style=flat-square)

**Frontend**  
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Bases de Datos & Analítica**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

**DevOps, Testing & Observabilidad**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

### 📌 Proyecto Destacado

#### ⚡ [OrderFlow](https://github.com/Joan-Acevedo/Orderflow) — *Backend event-driven de procesamiento de órdenes*
> Sistema distribuido con 4 microservicios en **Java 21 + Spring Boot 3.5** coordinados mediante **RabbitMQ 4.3** y **PostgreSQL 17**.

- **Confiabilidad en mensajería:** patrón **Outbox transaccional** (`FOR UPDATE SKIP LOCKED`), consumidores idempotentes, escalones de *retry*, DLQ y *circuit breaker* (Resilience4j).
- **Consistencia distribuida:** **Saga coreografiada** con compensación automática y validación de contratos con JSON Schema.
- **Observabilidad y calidad:** trazas distribuidas con OpenTelemetry + Jaeger, métricas en Prometheus/Grafana, reglas de arquitectura con ArchUnit y **tests de caos** en CI con Testcontainers.
