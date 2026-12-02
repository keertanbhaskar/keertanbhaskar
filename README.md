<div align="center">

# Hi, I'm Keertana 👋

### Backend & Full-Stack Software Engineer · Python · FastAPI · React

*I build AI-powered tools and backend systems, and I measure whether they actually work.*

![Open to](https://img.shields.io/badge/Open%20to-SDE%20%2F%20Backend%20Internships-2ea44f?style=for-the-badge)
![Graduating](https://img.shields.io/badge/Graduating-2027-0969da?style=for-the-badge)
![CGPA](https://img.shields.io/badge/CGPA-8.42%2F10-8957e5?style=for-the-badge)

[![Email](https://img.shields.io/badge/Email-keertanbhaskar@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:keertanbhaskar@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-keertana--bhaskar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/keertana-bhaskar/)
[![Mastodon](https://img.shields.io/badge/Mastodon-@Keertana-6364FF?style=flat-square&logo=mastodon&logoColor=white)](https://mastodon.social/@Keertana)

</div>

---

## 🧭 TL;DR for recruiters

I'm a final-year CSE student at **Alva's Institute of Engineering and Technology** (Karnataka, India) with a **Python developer internship at Infosys**, three shipped full-stack projects, and a habit of **testing and benchmarking what I build**. I'm looking for an **SDE or backend internship** where I can ship to real users and learn through code review.

## 📊 Results at a glance

| | |
|---|---|
| ⚡ **20–25%** | faster data-processing workflow after optimisation (Infosys internship) |
| ✅ **74.3%** | task success rate for SightLite, measured on 35 test tasks (26 completed, about 1.5 s per task) |
| 🔐 **JWT + Argon2** | authentication in DedupVault: 3 auth endpoints, 8 protected frontend routes |
| 🧪 **80%+** | target test coverage for DedupVault's Pytest suite (in progress) |

---

## 🚀 Featured projects

### 👁️ [SightLite](https://github.com/keertanbhaskar/SightLight-AI-Extension): AI browser automation Chrome extension
*Capstone · Sep – Oct 2026*

Turns typed or voice commands into structured browser actions, and **shows a preview before anything runs**, so the user stays in control.

```mermaid
flowchart LR
    A[Typed / voice command] --> B[Chrome extension - Manifest V3]
    B --> C[Structured browser action]
    C --> D{Preview and confirm}
    D -->|approved| E[Run action in browser]
    E --> F[(FastAPI + PostgreSQL)]
    F --> G[React analytics dashboard]
```

- FastAPI REST endpoints backed by **PostgreSQL**, plus a **React dashboard** that tracks task results
- **Evaluated on 35 test tasks:** 26 completed (**74.3%**) at about **1.5 s** per task
- Added **step limits, retries and confirmation prompts** so failures are handled safely

`Python` `FastAPI` `JavaScript` `React` `PostgreSQL` `Docker` `Chrome Manifest V3`

---

### 🗄️ [DedupVault](https://github.com/keertanbhaskar/DedupVault-Incremental-Backup-and-Restore-Tool): incremental backup and restore tool
*Nov 2026 – present (in progress)*

A full-stack backup management platform that avoids storing the same data twice.

- **SHA-256 chunk-level deduplication** with incremental backup and restore
- Modular REST API targeting **15–20+ endpoints**: authentication, backups, snapshots, storage analytics, integrity verification, file restoration
- **JWT authentication and Argon2 password hashing**, with SQLAlchemy + SQLite for user data
- Building an automated **Pytest** suite targeting **80%+ coverage** across API, auth, storage integrity and backup workflows

`Python` `FastAPI` `React` `SQLite` `SQLAlchemy` `Redis` `SHA-256` `Pytest`

---

### 📚 StudyAI: AI-powered learning assistant
*Jan – Mar 2026*

A full-stack learning assistant that answers questions with **Google Gemini + LangChain**.

- **Multi-turn conversations** with chat-history management, so follow-up questions keep their context
- React front end talking to a Node.js/Express backend that manages AI requests, conversation flow and live response rendering

`React` `Node.js` `Express` `LangChain` `Gemini API`

---

### 🚦 [Traffic Violation Pattern Detector](https://github.com/keertanbhaskar/-Smart-Traffic-Violation-Pattern-Detector)
*Built during my Infosys internship*

Processes traffic-violation records to identify **repeat offenders and high-risk areas**, with visualisations of **5+ traffic trends** for stakeholders.

`Python` `Data Analysis` `Visualisation`

---

### 🪞 [HireMirror](https://github.com/keertanbhaskar/HireMirror): AI recruiter-psychology simulator
*AI CareerForge Hackathon · built in a time-bound team*

Most candidates never find out *why* they were rejected. HireMirror lets you **see yourself the way recruiters see you**: it simulates a recruiter's thinking to surface the hidden signals that quietly cost people interviews.

- **Resume intelligence:** analyses a resume for the red flags and gaps a recruiter notices in the first few seconds
- **Pressure-based interviews:** simulates a high-stakes interview so weak spots show up under stress, not on the day
- **Behavioural analysis:** identifies hidden rejection signals in how a candidate comes across
- Full-stack build with separate **backend** and **frontend**, delivered within hackathon time limits

`AI` `Full-Stack` `Hackathon`

---

## 💼 Experience

**Software Development (Python) Intern · Infosys** *(virtual · Nov 2025 – Jan 2026)*
- Built a Python application that processes traffic-violation records to find repeat offenders and high-risk areas
- Developed data-analysis workflows and visualisations presenting more than five traffic trends
- Optimised the data-processing workflow, **cutting execution time by roughly 20–25%**

---

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) REST design · JWT · Argon2 |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) Chrome Extensions (MV3) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **AI / ML** | LLM integration · Gemini API · LangChain · RAG · Prompt engineering · Scikit-learn |
| **Testing** | Pytest · Unit & automated testing · Postman |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) CI/CD |
| **CS fundamentals** | Data structures & algorithms · OOP · Operating systems · Computer networks · DBMS |

---

## 🎓 Education & certifications

| | |
|---|---|
| **B.E. Computer Science & Engineering** (2023 – 2027) | Alva's Institute of Engineering and Technology, Moodbidri · **CGPA 8.42/10** |
| **XII (Science), 2023** | Sharanappa Meti PU College · 91.83% |
| **X, 2021** | Maharshi Valmiki Gramanthara H S · 95.68% |
| **Certifications** | Cloud Computing (NPTEL, 86%) · Computer Networks & Network Security (IBM/Coursera) · Python Fundamentals (Infosys Springboard) |

## 🤝 Involvement

- **Mind Mania** (college event): member of the organising team, handled task allocation and participant follow-ups
- **AI CareerForge Hackathon:** built HireMirror in a time-bound team
- **Ideathon:** GSSS Institute of Engineering and Technology for Women, Mysuru

---

## 🌱 Currently

- 🗄️ Building **DedupVault**: finishing the API, deduplication engine and test suite
- ⚙️ Going deeper on **FastAPI** and backend architecture
- 🧮 Practising **data structures and algorithms**
- 🐳 Getting better at **Docker** and deployment

**Languages:** English · Kannada · Hindi

---

<div align="center">

### 📫 Let's build something

I'm open to **SDE and backend internships** (Bengaluru, hybrid or remote).

**[keertanbhaskar@gmail.com](mailto:keertanbhaskar@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/keertana-bhaskar/)** · **[Mastodon](https://mastodon.social/@Keertana)**

</div>
