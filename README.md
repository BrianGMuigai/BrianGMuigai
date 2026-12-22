<div align="center">

# Hi there, I'm Brian Muigai 👋

### Backend Engineer · Java / Spring Boot · Python · C# · Relational Data Systems

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=34D399&center=true&vCenter=true&width=600&height=45&lines=Backend+Engineer;Java+%7C+Spring+Boot+%7C+Python+%7C+C%23;PostgreSQL+%7C+SQL+Server+%7C+Flyway;Reliable+APIs+and+data+layers" />
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=059669&center=true&vCenter=true&width=600&height=45&lines=Backend+Engineer;Java+%7C+Spring+Boot+%7C+Python+%7C+C%23;PostgreSQL+%7C+SQL+Server+%7C+Flyway;Reliable+APIs+and+data+layers" />
  <img alt="Backend engineer. Java, Spring Boot, Python and C#. PostgreSQL, SQL Server and Flyway." src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=059669&center=true&vCenter=true&width=600&height=45&lines=Backend+Engineer;Java+%7C+Spring+Boot+%7C+Python+%7C+C%23;PostgreSQL+%7C+SQL+Server+%7C+Flyway;Reliable+APIs+and+data+layers" />
</picture>

*I build reliable APIs and the data layers behind them.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brian-muigai/)&nbsp;
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:brianmuigai40@gmail.com)&nbsp;
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=flat&logo=vercel&logoColor=white)](https://brianmuigai.vercel.app/)&nbsp;
![Location](https://img.shields.io/badge/Nairobi,_Kenya-374151?style=flat&logo=googlemaps&logoColor=white)

</div>

---

## 👨‍💻 About Me

I'm a backend engineer building services in **Java / Spring Boot** and the relational data layer beneath them, with Python for supporting services and tooling. I care most about correctness under load: sound data models, deliberate transaction boundaries, and systems that are easy to test, observe and change.

**Recently:** built a hospital management backend (Spring Boot, PostgreSQL, Flyway) as an individual project. Open to backend roles.

## ⚙️ What I Work On

- 📡 **APIs:** RESTful services with strict request validation, cursor-based pagination and centralised exception handling
- 🗄️ **Data:** normalised schemas, compound indexes and versioned Flyway migrations on PostgreSQL and SQL Server, with isolation levels and locking (`UPDLOCK`) chosen per use case
- 📨 **Messaging & Caching:** event-driven services on Kafka, with Redis on the hot read paths
- ✅ **Quality:** unit and integration tests with JUnit and Mockito, enforced through CI on every change
- 📦 **Delivery:** multi-stage Docker builds, plus Bash and Python tooling to remove repetitive operational work

**A typical transactional pipeline:**

```text
Ingestion ──► Kafka (event queue) ──► Java service (business logic)
                                              │
                          ┌───────────────────┴───────────────────┐
                          ▼                                       ▼
                 Redis (hot cache)                  PostgreSQL / SQL Server
                                                    (ACID source of truth)
```

## 🧭 How I Work

- **Model the data first.** Most backend problems are cheaper to fix in the schema than in the code.
- **Make failure explicit.** Validate at the boundary, handle errors in one place and log with enough context to debug.
- **Automate what repeats.** If I do it twice, it becomes a script.
- **Keep code replaceable.** Simple, well-tested modules beat clever ones.

---

## 🛠️ Tech Stack

**Languages & Frameworks**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

**Data & Messaging**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DD0031?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)

**DevOps & Tooling**

![Docker](https://img.shields.io/badge/Docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Fedora](https://img.shields.io/badge/Fedora-294172?style=for-the-badge&logo=fedora&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

**Terminal Environment**

![Neovim](https://img.shields.io/badge/Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white)
![Tmux](https://img.shields.io/badge/Tmux-1BB91F?style=for-the-badge&logo=tmux&logoColor=white)
![Kitty](https://img.shields.io/badge/Kitty-000000?style=for-the-badge&logo=gnometerminal&logoColor=white)
![i3](https://img.shields.io/badge/i3-333333?style=for-the-badge&logo=i3&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)

---

## 🚀 Featured Projects

### [Hospital Management System](https://github.com/brian-labs/Hospital-System) · [Live Demo](https://hospitalsystems.vercel.app) · [API Health](https://hospital-system-31wf.onrender.com/api/health)

Full-stack hospital system: a Spring Boot API over a 53-table PostgreSQL schema that I designed, and a Next.js app for front-desk, clinical and billing staff. It covers patient intake, doctor scheduling and billing. Try it with `reception` / `Demo123!` (the free-tier API can take up to a minute to wake).

- **Concurrency and data integrity:** Partial unique indexes make double booking impossible at the database level, and pessimistic row locks (`SELECT ... FOR UPDATE`) inside explicit transactions guard payments and reschedules, so an invoice cannot be overpaid.
- **Domain modelling:** Appointments are a state machine, not mutable flags. When a doctor's availability changes, affected bookings are flagged automatically, and a reschedule runs as one atomic cancel-and-replace transaction that links the old and new appointment, who moved it and when.
- **Architecture and delivery:** Permission-based RBAC through stateless JWT claims, one exception hierarchy behind a single error contract, and 20 forward-only Flyway migrations built against a real PostgreSQL instance in GitHub Actions CI, with frontend unit tests (Vitest) in the same pipeline.
- **Frontend:** A time-grid doctor agenda, a rescheduling queue and permission-aware navigation in Next.js 16 with TypeScript and Tailwind.

`Java 25` `Spring Boot 4` `PostgreSQL` `Flyway` `Spring Security` `Next.js` `TypeScript` `Docker` `GitHub Actions`
### [Portfolio](https://github.com/BrianGMuigai/portfolio)
Personal site built with Next.js, TypeScript and Tailwind CSS, with CI running a type check and build on every push. Live at [brianmuigai.vercel.app](https://brianmuigai.vercel.app/).
`Next.js` `TypeScript` `Tailwind CSS` `GitHub Actions`

---

## 🤝 Let's Connect

I'm open to backend roles and happy to talk system design or data modelling.

- 💼 [LinkedIn](https://www.linkedin.com/in/brian-muigai/)
- 🌐 [Portfolio](https://brianmuigai.vercel.app/)
- 📧 [brianmuigai40@gmail.com](mailto:brianmuigai40@gmail.com)

---

<div align="center">

<h3><i>"Simplicity is prerequisite for reliability.<br>
Complexity is where the bugs hide."</i></h3>

<sub><b>🐧 Fedora • Bash • ☕</b></sub>

</div>
