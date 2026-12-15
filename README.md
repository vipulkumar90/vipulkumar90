<div align="center">

# Hi there, I'm Vipul Kumar 👋

### Software Engineer • Machine Learning Researcher

<div align="center">

[🇺🇸 English](./README.md) | [🇯🇵 日本語](./README.ja.md)

</div>

🎓 M.Eng. Student in AI Life Design @ **Kyushu Institute of Technology, Japan**

Building intelligent systems at the intersection of **Machine Learning**, **Healthcare AI**, and **Software Engineering**.

<p>
<a href="https://www.linkedin.com/in/vipulkumar90/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:vipulchaudhary64@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/vipulkumar90"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
</p>

</div>

---

## 👨‍💻 About Me

I'm a Master's student in **AI Life Design** at **Kyushu Institute of Technology** with **3+ years of professional software engineering experience** building enterprise applications before transitioning into AI research.

My work focuses on developing **intelligent healthcare systems** using **Machine Learning**, **Human Activity Recognition**, and **Large Language Models**. I enjoy building reproducible research pipelines with the same engineering practices used in production software.

**Current research:** whether a large language model can tune physics-based data augmentation per activity for wearable-sensor HAR. In my controlled study on the REALWORLD dataset, it did not beat the shared PPDA setting (test macro F1 72.7% vs 74.5%). One candidate reason: the validation feedback never showed a frequent error (walking predicted as running) that appears on unseen test subjects. [Code and write-up](https://github.com/vipulkumar90/ppda-llm). Paper submitted to SOFT Kyushu 2026 (decision pending).

---

## 🔬 Research Interests

- 🧠 Human Activity Recognition (HAR)
- 🎧 Audio Activity Recognition
- 🏥 Healthcare AI
- 🤖 Large Language Models
- 🔍 Explainable AI
- 🦴 Pose Estimation
- 🔒 Privacy-Preserving AI
- 📊 Feature Engineering

---

## 🚀 Featured Projects

### 🔬 Research

| Project | Description |
|---------|-------------|
| 🧪 **[LLM-guided PPDA](https://github.com/vipulkumar90/ppda-llm)** | Controlled study: can an LLM choose activity-specific augmentation settings for physics-based IMU data augmentation (PPDA/WIMUSim)? REALWORLD, DeepConvLSTM, 3 seeds, 2 controls. Result: no gain over the shared setting; PPDA itself adds about 8.7 points of test macro F1 over no augmentation. Fork of [STRCWearlab/PPDA](https://github.com/STRCWearlab/PPDA). |
| 🧠 **[Human Activity Recognition](https://github.com/vipulkumar90/pose-based-human-activity-recognition)** | Machine learning pipeline for recognizing human activities from 2D pose estimation using feature engineering and subject-independent (LOSO) evaluation. |
| 🎧 **CareSoundAI** | Privacy-preserving Android application for elderly monitoring using environmental audio recognition and local LLM explanations. |
| 📄 **[Paper Knowledge Extractor](https://github.com/vipulkumar90/paper-knowledge-extractor)** | Python pipeline that converts research papers into structured JSON using Marker, local LLMs, Pydantic validation and SQLite. |

### 🎮 Interactive projects (live)

| Project | Description |
|---------|-------------|
| 💡 **[Bits to Brains](https://vipulkumar90.github.io/bits-to-brains/)** | A 3D voxel motherboard that explains how computers work: 8 parts, 8 tiny games, 3 art styles. English / 日本語. |
| 🕳️ **[Black Hole Explainer](https://vipulkumar90.github.io/black-hole-explainer/)** | Interactive explainer with a real-time gravitational lensing shader, a sandbox and a lab. English / 日本語. |
| 🌆 **[Pixel Worlds](https://pixel-worlds.career-bloom.workers.dev)** | Living full-screen pixel-art worlds with computed 2D light, day-night cycle and weather (WebGL2, installable PWA). English / 日本語. |
| 🌾 **[Satoyama Days](https://satoyama-days.career-bloom.workers.dev)** | A cozy 8-bit farming game set in a Japanese mountain village. English / 日本語. |
| 🕵️ **[返事は来週 / Reply Next Week](https://henji-wa-raishu.career-bloom.workers.dev)** | A mystery visual novel that teaches Japanese (JLPT N3 target); Volume 1 is playable. |
| 🌱 **[Career Bloom](https://career-bloom.career-bloom.workers.dev)** | A game-like English-learning app with story lessons and mini-games. |
| 💮 **[Hanamaru Dojo](https://hanamaru-dojo.career-bloom.workers.dev)** | Class score tracker with student boards, levels and stamps, built for a Japanese-language teacher. |

### 🤖 Automation

| Project | Description |
|---------|-------------|
| 💼 **[Job Alert](https://github.com/vipulkumar90/job-alert)** | Monitors Japanese job websites and sends Discord notifications for newly posted jobs. |
| 🐄 **[Ushi Facts](https://github.com/vipulkumar90/ushi-facts)** | Serverless Python Discord bot that posts bilingual AI facts using GitHub Actions. |
| 🔤 **[Kotoba Bridge](https://github.com/vipulkumar90/kotoba-bridge)** | Discord bot for context-aware English ↔ Japanese translation with interchangeable LLM providers. |

---

## 🏕️ Healthcare Innovation Bootcamp

<p align="center">
  <!-- BOOTCAMP BANNER PLACEHOLDER -->
  <img src="./assets/bootcamp-banner.jpeg"
       width="900"
       alt="Healthcare Innovation Bootcamp">
</p>

**Fujita Hospital · Summer 2026 · Japan**

A 10-day healthcare innovation bootcamp focused on Design Thinking,
AI-assisted innovation, user research, rapid prototyping, and
validation in a healthcare environment.

### 🧠 What I Learned

The bootcamp introduced a structured Design Thinking process:

| Discover | Define | Ideate | Prototype | Validate |
|----------|--------|--------|-----------|----------|
| Observation | 5 Whys | Crazy 8s | Rapid Prototyping | User Testing |
| Interviews | Empathy Maps | Storyboarding | Low-fidelity UX | Feedback |
| AEIOU | Journey Maps | Decision Sprints | Iteration | Validation Grid |
| Opportunity Mapping | HMW Questions | — | — | Impact / Effort |

### 🛠️ What I Built

**Rehabilitation Progress Visualizer**

A therapist-guided healthcare application designed to make
rehabilitation progress visible and understandable to patients.

The prototype represents rehabilitation as a journey across Japan,
where achieving rehabilitation milestones progressively moves the
patient from **Hokkaido → Tokyo**.

### 🔄 From Idea to Prototype

**🌸 Initial Concept: Japanese Garden**

Progress was represented through a garden that became richer as
rehabilitation milestones were achieved.

⬇️ **User Validation**

The visual approach was well received, but users did not always
understand where the journey was leading.

⬇️ **Design Iteration**

**🗾 Current Concept: Japan Journey**

The garden metaphor was replaced with a journey that communicates
both **progress and direction**.

### 👥 My Contributions

- Contributed to prototype development and implementation
- Worked on UI/UX iteration
- Incorporated patient and therapist feedback
- Helped translate rehabilitation milestones into visual experiences
- Contributed to testing and refinement

### 💡 Key Takeaway

> Building healthcare technology isn't only about the technology itself.
> Understanding users, validating assumptions, and iterating based on
> feedback are equally important.

---

## 💻 Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

### Machine Learning

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1A73E8)
![Optuna](https://img.shields.io/badge/Optuna-2F5BEA)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

### Frontend & Web

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)

### Backend & Databases

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

### Tools

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-45BA63?logo=playwright&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)

---

## 🧪 Research & Engineering

<table>
<tr>
<td valign="top" width="50%">

### 🔬 Research

- Human Activity Recognition
- Pose-based Activity Recognition
- Audio Activity Recognition
- Feature Engineering
- Explainable AI
- Experimental Evaluation
- Hyperparameter Optimization
- Machine Learning Pipelines

</td>

<td valign="top" width="50%">

### ⚙️ Software Engineering

- REST APIs
- Microservices
- ASP.NET Core
- Python Automation
- Web Scraping
- System Design
- GitHub Actions
- Enterprise Software Development

</td>
</tr>
</table>

---

## 💼 Professional Experience

**Senior Software Engineer**  
**IDEMIA** · Apr 2025 – Mar 2026

- Enterprise biometric systems
- Desktop & web application development

**Software Consultant**  
**NashTech** · Nov 2023 – Feb 2025

- REST APIs
- .NET
- Angular
- SQL
- Unit Testing

**Software Developer**  
**Nagarro** · Jul 2022 – Oct 2023

- Enterprise web applications
- Accessibility engineering

---

## 🎓 Education

**Master of Engineering**

AI Life Design

📍 Kyushu Institute of Technology, Japan

---

**Bachelor of Technology**

Electronics & Communication Engineering

Bharati Vidyapeeth's College of Engineering

---

## 🌱 Currently Learning

- Human Activity Recognition
- Explainable AI
- Healthcare AI
- Edge AI
- Japanese 🇯🇵

---

## 📈 GitHub Statistics

<div align="center">

<img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vipulkumar90&theme=github_dark" />

<br><br>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vipulkumar90&theme=github_dark" />

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=vipulkumar90&theme=github_dark" />

<br><br>

<img width="70%" src="https://streak-stats.demolab.com?user=vipulkumar90&theme=github-dark&hide_border=true" />

</div>

---

## 🤝 Let's Connect

📧 **Email:** vipulchaudhary64@gmail.com

💼 **LinkedIn:** https://www.linkedin.com/in/vipulkumar90/

---

<div align="center">

> *"I enjoy building intelligent systems that bridge academic research and production-quality software."*

</div>
