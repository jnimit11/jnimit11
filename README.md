<div align="center">

<img src="./assets/hero.svg" alt="Nimit Jain — Full-Stack AI Engineer | Software Developer" width="100%" />

<p><sub>Jaipur, India &nbsp;·&nbsp; B.Tech Computer Science &amp; Engineering, 2027 &nbsp;·&nbsp; Seeking internships (PPO) &amp; full-time SDE / AI roles</sub></p>

<p>
  <a href="https://nimitjain-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-nimitjain--portfolio-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D1117" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/nimit-jain11/">
    <img src="https://img.shields.io/badge/LinkedIn-nimit--jain11-38BDF8?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn" />
  </a>
  <a href="https://github.com/jnimit11?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-jnimit11-6366F1?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="GitHub Repositories" />
  </a>
</p>

</div>

<br />

<img src="./assets/divider.svg" alt="" width="100%" />

## About Me

- Full-stack application development with React, Node.js, and PostgreSQL.
- Building AI-powered products with practical LLM integrations.
- Backend engineering: REST APIs, auth, validation, and data modeling.
- RAG pipelines, embeddings, and AI agent workflows.
- Focused on clean, verifiable engineering and practical problem solving.

## Current Focus

- DSA and interview preparation in Python.
- Backend architecture and concurrency reliability.
- Agentic AI and retrieval-grounded RAG systems.
- Cloud infrastructure and DevOps fundamentals (learning).
- System design fundamentals.

<br />

<img src="./assets/divider.svg" alt="" width="100%" />

## Technology Stack

**Languages**  
<img src="https://skillicons.dev/icons?i=js,ts,py&theme=dark" height="32" alt="JavaScript, TypeScript, Python" />
<img src="https://img.shields.io/badge/SQL-161B26?style=for-the-badge&logo=postgresql&logoColor=38BDF8" height="28" alt="SQL" />

**Frontend**  
<img src="https://skillicons.dev/icons?i=react,vite,tailwind&theme=dark" height="32" alt="React, Vite, Tailwind CSS" />
<img src="https://img.shields.io/badge/Next.js_(Portfolio)-161B26?style=for-the-badge&logo=nextdotjs&logoColor=white" height="28" alt="Next.js used in portfolio" />

**Backend**  
<img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" height="32" alt="Node.js, Express" />
<img src="https://img.shields.io/badge/REST_APIs-161B26?style=for-the-badge&logo=fastapi&logoColor=A78BFA" height="28" alt="REST APIs" />

**Databases**  
<img src="https://skillicons.dev/icons?i=postgres,prisma&theme=dark" height="32" alt="PostgreSQL, Prisma" />
<img src="https://img.shields.io/badge/Drizzle-161B26?style=for-the-badge&logo=drizzle&logoColor=C5F74F" height="28" alt="Drizzle ORM" />
<img src="https://img.shields.io/badge/Pinecone-161B26?style=for-the-badge&logoColor=38BDF8" height="28" alt="Pinecone" />

**AI Engineering**  
<img src="https://img.shields.io/badge/Gemini-161B26?style=for-the-badge&logo=googlegemini&logoColor=8B5CF6" height="28" alt="Google Gemini" />
<img src="https://img.shields.io/badge/LangChain-161B26?style=for-the-badge&logo=langchain&logoColor=38BDF8" height="28" alt="LangChain" />
<img src="https://img.shields.io/badge/RAG-161B26?style=for-the-badge&logoColor=A78BFA" height="28" alt="RAG" />
<img src="https://img.shields.io/badge/Embeddings-161B26?style=for-the-badge&logoColor=818CF8" height="28" alt="Embeddings" />
<img src="https://img.shields.io/badge/Google_ADK-161B26?style=for-the-badge&logo=google&logoColor=38BDF8" height="28" alt="Google ADK" />
<img src="https://img.shields.io/badge/MCP-161B26?style=for-the-badge&logoColor=A78BFA" height="28" alt="MCP" />
<img src="https://img.shields.io/badge/AI_Agent_Workflows-161B26?style=for-the-badge&logoColor=818CF8" height="28" alt="AI Agent Workflows" />

**Cloud & DevOps**  
<img src="https://skillicons.dev/icons?i=docker&theme=dark" height="32" alt="Docker" />
<img src="https://img.shields.io/badge/Learning:_Cloud_%26_CI/CD-161B26?style=for-the-badge&logoColor=94A3B8" height="28" alt="Learning Cloud infrastructure and CI/CD" />

**Tools**  
<img src="https://skillicons.dev/icons?i=git,github,postman&theme=dark" height="32" alt="Git, GitHub, Postman" />

<br />

<img src="./assets/divider.svg" alt="" width="100%" />

## Featured Projects

### AutoWiki — AI-Powered GitHub Repository Intelligence &nbsp;<code>FLAGSHIP</code> &nbsp;<code>DEPLOYED</code>

<a href="https://github.com/jnimit11/autowiki">
  <img src="https://raw.githubusercontent.com/jnimit11/autowiki/main/assets/screenshots/landing-page.png" alt="AutoWiki Landing Page" width="100%" />
</a>

> **Problem:** Navigating unfamiliar codebases requires tracing routes, background jobs, and schemas across many files, while static documentation drifts quickly and ungrounded LLM chats hallucinate file paths.

- **What it does:** Indexes **public** GitHub repositories into 768-dimensional Pinecone vector namespaces, generates structured 4-page Markdown wikis, and powers source-cited RAG Q&amp;A with persistent conversation history.
- **Engineering challenge:** Keeping indexing reliable under Gemini free-tier embedding rate limits (`429`) and strict vector dimensions — solved with a 4-checkpoint **Inngest 4** workflow that validates 768-dim vectors before upsert, honors `RetryInfo` backoff, and replaces Pinecone namespaces only after embeddings succeed.
- **Stack:** React 19 · Vite · Tailwind CSS · Express 5 · Prisma 7 · PostgreSQL · Pinecone · LangChain · Google Gemini · Inngest 4 · Octokit

<p>
  <a href="https://github.com/jnimit11/autowiki"><img src="https://img.shields.io/badge/GitHub-Repository-161B26?style=flat-square&logo=github&logoColor=white" alt="AutoWiki Repository" /></a>
  <a href="https://frontend-gold-omega-vsd3v6j8pa.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-Vercel-8B5CF6?style=flat-square&logo=vercel&logoColor=white" alt="AutoWiki Live Demo" /></a>
</p>

<br />

### Cinevo — Full-Stack Movie Ticket Booking Platform &nbsp;<code>DEPLOYED</code>

<p>
  <a href="https://github.com/jnimit11/cinevo--ticket-booking-platform">
    <img src="https://raw.githubusercontent.com/jnimit11/cinevo--ticket-booking-platform/main/assets/screenshots/home-catalogue.png" alt="Cinevo Home Catalogue" width="640" />
  </a>
</p>

<p>Full-stack cinema booking platform featuring server-side movie search &amp; pagination, showtime scheduling, an interactive 220-seat selection grid with live pricing and a 12-seat cap, JWT authentication, and admin management.</p>

- **Stack:** React 19 · Vite 8 · Tailwind CSS 4 · Express 5 · Drizzle ORM · PostgreSQL 17 · Zod · JWT · Docker

<p>
  <a href="https://github.com/jnimit11/cinevo--ticket-booking-platform"><img src="https://img.shields.io/badge/GitHub-Repository-161B26?style=flat-square&logo=github&logoColor=white" alt="Cinevo Repository" /></a>
  <a href="https://cinevo-ticket-booking-platform.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-Vercel-38BDF8?style=flat-square&logo=vercel&logoColor=white" alt="Cinevo Live Demo" /></a>
</p>

### Other Work

| Project | Status | Summary |
| :--- | :--- | :--- |
| **[Portfolio Website](https://nimitjain-portfolio.vercel.app/)** | `DEPLOYED` · *Private source repository* | Personal developer portfolio built with **Next.js** and deployed on Vercel. |
| **[Auth-with-ts](https://github.com/jnimit11/Auth-with-ts)** | `IN PROGRESS — EARLY-STAGE SCAFFOLD` | TypeScript authentication backend scaffold with Express 5, Drizzle ORM, PostgreSQL, Zod, and Docker Compose. |

<br />

<img src="./assets/divider.svg" alt="" width="100%" />

## GitHub Analytics

<div align="center">

<p>
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=jnimit11&show_icons=true&hide_rank=true&hide_border=true&disable_animations=true&bg_color=0d1117&title_color=a78bfa&icon_color=38bdf8&text_color=c9d1d9" alt="Nimit Jain GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jnimit11&layout=compact&hide_border=true&disable_animations=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9" alt="Nimit Jain Top Languages" />
</p>

<p>
  <img width="92%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=jnimit11&theme=github_dark" alt="Nimit Jain Contribution Activity Graph" />
</p>

<sub>Live data via GitHub public API. If any card fails to load, view activity directly at <a href="https://github.com/jnimit11">github.com/jnimit11</a>.</sub>

</div>

<br />

<img src="./assets/divider.svg" alt="" width="100%" />

## Problem Solving (DSA)

- **[neetcode-submissions-dsa](https://github.com/jnimit11/neetcode-submissions-dsa)** — **46 Python problem folders** under `Data Structures & Algorithms/`, synced from NeetCode.io.
- **[dsa-journey](https://github.com/jnimit11/dsa-journey)** — **12 topic folders · 26 Python files** implementing arrays, sorting, recursion, divide &amp; conquer, linked lists, stacks, queues, hashing, heaps, BSTs, tree traversal, and graphs from scratch.

## Experience & Education

**AI Engineering Intern — KVONTECH Consultancy Pvt. Ltd.** · Jaipur, India  
*July 2026 – August 2026*
- Worked on AI/GenAI application workflows using RAG, embeddings, vector search, and LLM APIs.
- Built backend service integrations and troubleshot data retrieval and API response issues across integrated components.

**B.Tech, Computer Science & Engineering — Vivekananda Global University (VGU), Jaipur**  
*Graduating 2027*

- ChaiCode: GenAI Engineering Cohort · Fullstack Engineering Cohort
- Google Cloud Hackathon · Code Red Triathlon 4.0 · AI Impact Summit 2026, New Delhi

<br />

<img src="./assets/divider.svg" alt="" width="100%" />

<div align="center">

### Connect With Me

<p>
  <a href="https://nimitjain-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-Visit_Site-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D1117" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/nimit-jain11/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-38BDF8?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn" />
  </a>
  <a href="https://github.com/jnimit11">
    <img src="https://img.shields.io/badge/GitHub-Follow-6366F1?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="GitHub" />
  </a>
</p>

</div>
