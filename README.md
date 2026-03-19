# Hi, I'm Sunil Reddy 👋

### Senior Java Backend Engineer | Banking & Insurance Domain | 7+ Years

I build production-grade backend systems with a focus on **reliability, scalability, and clean architecture**.  
Currently working in the **BFSI domain** — designing microservices, integrating AI/LLM APIs, and solving real concurrency and distributed systems problems.

---

## 🛠️ Tech Stack

**Languages & Frameworks**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

**Databases & Caching**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Messaging & Resilience**  
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Resilience4j](https://img.shields.io/badge/Resilience4j-2C5F2E?style=for-the-badge&logoColor=white)

**DevOps & Tools**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)

**AI Integration**  
![Groq](https://img.shields.io/badge/Groq_AI-FF6B35?style=for-the-badge&logoColor=white)
![LLM](https://img.shields.io/badge/LLM_APIs-412991?style=for-the-badge&logoColor=white)

---

## 🚀 Top latest pinned Projects

### 🏦 [Loan Application System](https://github.com/SunilReddy93/Loan-Application-System)
> Production-grade microservices system for loan lifecycle management in the banking domain

**What's inside:**
- Microservices architecture with Netflix Eureka service discovery (tough not required in kubernetes setup)
- Pessimistic row locking (`SELECT FOR UPDATE`) to prevent concurrent double-approval
- Idempotency keys to eliminate duplicate loan applications
- Redis caching + Bucket4j rate limiting + Resilience4j circuit breaker
- Full Kubernetes deployment on minikube (Deployments, Services, ConfigMaps)
- Complete loan lifecycle: `APPLIED → UNDER_REVIEW → APPROVED → DISBURSED → CLOSED`

`Java` `Spring Boot` `MySQL` `Redis` `Docker` `Kubernetes` `Eureka` `Resilience4j` `Bucket4j` `JWT`

---

### 🤖 [Claims Processing API](https://github.com/SunilReddy93/AI-Integrated-Claims-Processing-System)
> AI-integrated, event-driven claims microservice for the insurance domain with real-time fraud detection

**What's inside:**
- Real-time fraud scoring via **Groq AI** (llama-3.3-70b-versatile) — LOW / MEDIUM / HIGH risk
- Circuit breaker on AI calls — claim submission never fails if AI is down
- Redis caching cuts repeated AI API calls by ~60%
- Kafka event-driven notification pipeline — zero coupling between services
- Idempotency keys + per-user rate limiting (Bucket4j)
- Claim lifecycle: `SUBMITTED → UNDER_REVIEW → APPROVED → SETTLED / REJECTED`

`Java` `Spring Boot` `MySQL` `Redis` `Kafka` `Groq AI` `Resilience4j` `OpenFeign` `Docker` `JWT`

---

## 📊 What I Focus On

```
✅ Distributed Systems     — Microservices, service discovery, inter-service communication
✅ Data Integrity          — Transactions, ACID, row locking, idempotency
✅ Performance             — Redis caching, DB indexing, query optimization
✅ Resilience              — Circuit breakers, retries, fallbacks, rate limiting
✅ AI Integration          — LLM APIs, fraud detection, intelligent automation
✅ DevOps                  — Docker, Kubernetes, CI/CD pipelines
```

---

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sunil-reddy-bengaluru/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sunilreddy814@gmail.com)

---

*Currently open to Senior Java Backend Engineer opportunities in Banking, Insurance, and Fintech domains.*
