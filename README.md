<h1 align="center">David Correa · Java Backend Developer</h1>
 
<p align="center">
  <b>I design, build and deploy backend systems: from domain model to production ☁️</b><br/>
  🟢 Open to backend roles · Medellín, Colombia<br/>
  <a href="https://www.linkedin.com/in/david-correa-563a94265/">LinkedIn</a> · <a href="mailto:davidcq55@gmail.com">davidcq55@gmail.com</a>
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Java_21-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge" alt="AWS"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>
 
---
 
## 🚀 Arka — B2B e-commerce backend on AWS
 
### [▶ Try the API](https://api.arkadistributions.co/swagger-ui/index.html) · [📖 See the architecture](https://docs.arkadistributions.co)
 
- 🧱 **Two services, hexagonal architecture**: [arka-auth](https://github.com/Davyd17/back-arka-auth) and [arka-core](https://github.com/Davyd17/back-arka-core)
- 🧪 **Tests run before every deploy**: JUnit 5, Testcontainers, MockMvc
- 🔁 **Asynchronous reports and notifications** with Amazon SQS
- 🚢 **CI/CD** with CodePipeline to Amazon ECS, served over HTTPS
 
```mermaid
flowchart LR
    C([Client]) -->|HTTPS| N[Nginx]
    N --> A[arka-auth]
    N --> O[arka-core]
    A --> DA[(PostgreSQL)]
    O --> DO[(PostgreSQL)]
    O <--> Q[[Amazon SQS]]
```
 
## 💈 Elegant Empire — booking app for a barbershop
 
### [▶ Visit the live app](https://elegant-empire.co)
 
- 📱 **Mobile-first booking**, built in a team of two with Laravel, Livewire and MySQL
- 🐳 **I handled the deployment**: Docker (app + database) on a **512 MB** DigitalOcean droplet
- 🏗️ **Next:** multi-tenant support, so each business can customize features and design
 
<sub>Commercial project, private repository.</sub>
 
---
 
<sub><b>Also:</b> Spring Security · JWT · Nginx · SES · Lambda · EventBridge · Preparing for AWS Solutions Architect Associate</sub>
