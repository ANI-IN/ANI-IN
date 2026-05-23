<h1 align="center">Animesh Kumar</h1>
<h3 align="center">AI Product Manager · Builder-PM Who Ships with Code & Low-Code</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/ANI-IN/">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>&nbsp;
  <a href="https://x.com/animeshkcm">
    <img src="https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white" alt="X" />
  </a>&nbsp;
  <a href="https://www.leetcode.com/ANI-IN">
    <img src="https://img.shields.io/badge/LeetCode-FFA116.svg?logo=leetcode&logoColor=white" alt="LeetCode" />
  </a>
</p>

---

## About

I'm an **AI Product Manager** at **Interview Kickstart** who doesn't just write specs. I **build**. I prototype AI products hands-on (full-stack code or n8n/Zapier low-code), ship fast to validate ideas, and then drive the roadmap. My background spans **product management, technical recruiting, and software engineering**, which means I can scope an LLM feature, evaluate the engineering trade-offs, judge the talent to build it, and own the outcome end-to-end.

**What makes me different:** Most PMs talk about AI. I build multi-agent systems, RAG pipelines, and multi-modal SaaS products, then translate the build into product decisions, trade-offs, and measurable outcomes. Code or low-code, weekend prototype or production spec.

---

## How I Work as an AI PM

| | |
|---|---|
| **LLM Product Sense** | Model selection & trade-offs (quality vs. cost vs. latency) · prompt engineering · structured outputs |
| **RAG & Grounding** | Retrieval-augmented generation · vector databases (Pinecone, Chroma) · reranking · hallucination prevention |
| **AI Agents & Orchestration** | Multi-agent architectures (LangGraph) · tool-use · supervisor routing · human-in-the-loop |
| **Rapid Prototyping** | Full-code (Python, JS/TS, React, Node) + **low-code (n8n, Zapier)**, idea to working demo in days, not months |
| **Responsible AI** | PII redaction · prompt injection detection · audit trails · deterministic scoring guardrails |
| **Product Execution** | Roadmapping · prioritization · discovery · cross-functional leadership · data-driven decisions |

---

## Currently

**Associate Product Manager (APM-2)** · Interview Kickstart
- **Own the Software & Systems pod** spanning 7 technical domains: full-stack, frontend, backend, cloud, embedded, test, and system design interview preparation programs
- Developing and scaling AI/GenAI curriculum and capstone projects that become hands-on student builds (multi-agent systems, RAG, NL→SQL)
- Engage directly with **Subject Matter Experts (SMEs)** across engineering disciplines to keep curriculum aligned with current industry hiring trends and emerging tech (GenAI, LLM tooling, cloud-native patterns)
- Scope end-to-end program requirements: define learning outcomes, design capstone specs, coordinate with SMEs and content teams, and track learner engagement

<!-- Add past PM/SPM and Technical Recruiter experience below when ready:

**[Title]** · [Company] · [Dates]
- [Owned X product/feature for Y users, driving Z metric]
- [Add quantified bullets]

**Technical Recruiter** · [Company] · [Dates]
- [Sourced/screened engineering talent; closed X positions in Y months]
- [Add: time-to-fill, offer-accept rate, pipeline size]
-->

---

## Selected AI Projects

### 1. Multi-Agent Customer Support System &nbsp;`code`
**[Repo →](https://github.com/ANI-IN/Multi-Agent-Customer-Support)** &nbsp;·&nbsp; **[Live Demo →](https://huggingface.co/spaces/animeshkcm/Multi-Agent-Customer-Support)** &nbsp;·&nbsp; ⭐ 12 &nbsp; 🍴 21

- **Problem:** Single-LLM chatbots hallucinate on operational queries (order lookups, invoice details) because they lack structured data access and verification
- **AI approach:** Designed a **LangGraph supervisor** routing to specialized sub-agents (catalog + invoice), each with parameterized SQL tools. Chose **GPT-4o-mini** (temperature 0) for deterministic, cost-efficient responses. Added identity verification gate, long-term memory (set-union writes), and human-in-the-loop escalation
- **What shipped:** Production-grade multi-agent system with 9 tools, 3-tier trust model, and Gradio UI, deployed on HuggingFace Spaces
- **Outcome:** 28 deterministic tests, CI/CD pipeline, anti-hallucination grounding via tools-only answer sourcing. Community-validated: most-forked AI project in portfolio

---

### 2. Call Center Intelligence System &nbsp;`code`
**[Repo →](https://github.com/ANI-IN/Call-Center-Intelligence-System)** &nbsp;·&nbsp; **[Live Demo →](https://huggingface.co/spaces/animeshkcm/call-center-intelligence)**

- **Problem:** Call centers review <5% of calls manually. Inconsistent quality scoring, missed compliance violations, no audit trail
- **AI approach:** Built a **7-node LangGraph pipeline**: local Whisper transcription → prompt injection detection (22 regex patterns) → PII redaction → LLM summarization → deterministic 5-dimension QA scoring (weighted rubric). Evaluated 3 LLM providers (**GPT-4o**, Gemini 2.0 Flash, Groq Llama 3.3 70B) for quality/cost/latency trade-offs
- **What shipped:** End-to-end call QA automation with compliance-grade audit logging, PDF/JSON exports, and Gradio dashboard (analyze, history, observability tabs)
- **Outcome:** Enables 100% call coverage vs. <5% manual. Security-first: PII masking, injection scanning, append-only audit trails. 22 unit + 2 integration + 2 security tests

---

### 3. Quick.ai: Multi-Modal Content SaaS &nbsp;`code`
**[Repo →](https://github.com/ANI-IN/Full-Stack-AI-SaaS-App)**

- **Problem:** Content creators juggle 4-5 separate AI tools (text, image, editing, resume) with no unified workspace
- **AI approach:** Evaluated and integrated **3 AI/media APIs**: **Google Gemini 2.0 Flash** (text generation, resume review), **Clipdrop** (text-to-image), **Cloudinary AI** (background/object removal), weighing output quality, latency, and per-call cost. Chose Gemini via OpenAI-compatible SDK for flexibility
- **What shipped:** Full-stack SaaS (React + Express + NeonDB) with 6 AI-powered tools, Clerk auth with Free/Premium subscription tiers, community publishing hub, and Vercel deployment
- **Outcome:** 9 API endpoints, 10 feature pages. End-to-end product ownership: auth, monetization (plan gating), AI integration, and deployment

---

### 4. AI Database Analyst: NL→SQL Engine &nbsp;`code`
**[Repo →](https://github.com/ANI-IN/AI-Database-Analyst)** &nbsp;·&nbsp; **[Live →](https://neon-database.vercel.app)**

- **Problem:** Non-technical teams can't query complex educational session data without SQL knowledge or analyst support
- **AI approach:** Designed a **3-stage LLM pipeline** using **Groq Llama 3.3 70B**: (1) entity extraction with fuzzy matching (Fuse.js), (2) context-aware SQL generation against a star schema, (3) executive summary. All stages at temperature 0 for deterministic outputs
- **What shipped:** Natural-language query interface with auto-visualization (Chart.js), SQL transparency, and intelligent chart-type selection, deployed on Vercel
- **Outcome:** Democratized data access for non-technical teams. Star schema design (1 fact + 4 dimension tables) with 9 architecture diagrams documenting the system

---

### 5. Grounded RAG Metrics Agent &nbsp;`low-code · n8n`
**[Repo →](https://github.com/ANI-IN/Grounded-Retrieval-Augmented-Metrics-Intelligence-Agent-with-n8n)**

- **Problem:** Business teams need ad-hoc answers from scattered documents (reports, catalogs, spreadsheets) but can't write queries, and generic chatbots hallucinate
- **AI approach:** Built a **24-node n8n workflow** with a full RAG pipeline: document ingestion (type-aware chunking) → **OpenAI text-embedding-3-large** embeddings → **Pinecone** vector storage with namespace isolation → **Cohere Rerank** for precision → grounded answer generation with **explicit refusal when the answer isn't in the source**
- **What shipped:** Production-ready low-code RAG agent with hallucination prevention, streaming responses, and conversation memory, validated in days, not sprints
- **Outcome:** Demonstrated rapid AI prototyping velocity. From idea to working RAG agent without writing backend code. 4 external API integrations orchestrated visually

> **Also built with n8n + Zapier:** [Multi-Agent Healthcare Assistant](https://github.com/ANI-IN/AI-Driven-Multi-Agent-Healthcare-System-with-n8n) (GPT-4o coordinator + 3 sub-agents, 26 nodes) · [Automated Client Inquiry Responder](https://github.com/ANI-IN/Intelligent-Client-Inquiry-Response-System-with-n8n) (GPT-4o-mini, <2 min response SLA, ~$0.001/email)

---

### 6. Agentic Navigator &nbsp;`code · open learning tool`
**[Repo →](https://github.com/ANI-IN/agentic-navigator)**

- **Problem:** PMs, engineers, and developers curious about Agentic AI and RAG lack a structured, hands-on starting point that doesn't require paid courses or deep ML background
- **What I built:** A browser-based interactive learning platform with 22 modules across 6 progressive phases (LLM fundamentals → tokens & context → prompting → RAG → agentic patterns → production & observability). Includes quizzes with deterministic shuffling, XP/streak gamification, per-module notes with markdown export, and a RAG evaluation playground
- **Why it matters:** Designed as a zero-barrier entry point for anyone getting started with AI. No signup, no payment, fully client-side (React + Vite, 96KB gzipped). Built to help the community learn the same concepts I apply in my AI product work
- **Outcome:** 22-module curriculum shipping as a single SPA. CI/CD, Docker support, and deployment configs for Vercel/Netlify/Cloudflare out of the box

---

## Technical Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

> I keep the full engineering stack sharp so I can prototype fast, evaluate technical trade-offs with my engineering team, and never be blocked on "is this feasible?"

---

## Problem-Solving & DSA

Algorithmic thinking and consistent execution. A credibility signal for technical AI PM conversations.

![](https://leetcard.jacoblin.cool/ANI-IN?ext=heatmap)

---

## Education

**B.Tech, Computer Science** · Graphic Era University, Dehradun · **GPA: 8.99 / 10**

<!-- Add certifications here when available:
## Certifications
- [Certification Name] · [Issuer] · [Year]
-->

---

<details>
<summary>📊 GitHub Stats</summary>
<br>

![](https://github-readme-stats.vercel.app/api?username=ANI-IN&theme=dark&hide_border=true&include_all_commits=true&count_private=false)
![](https://github-readme-streak-stats.herokuapp.com/?user=ANI-IN&theme=dark&hide_border=true)
![](https://github-readme-stats.vercel.app/api/top-langs/?username=ANI-IN&theme=dark&hide_border=true&include_all_commits=true&count_private=false&layout=compact)

</details>

---

<p align="center">
  <strong>Let's connect. I'm always up for conversations about AI product building, multi-agent systems, and shipping AI that actually works.</strong><br><br>
  <a href="https://www.linkedin.com/in/ANI-IN/">LinkedIn</a> · <a href="https://x.com/animeshkcm">X / Twitter</a> · <a href="https://www.leetcode.com/ANI-IN">LeetCode</a>
  <!-- Add: <a href="mailto:your@email.com">Email</a> · <a href="link-to-resume">Resume</a> -->
</p>
