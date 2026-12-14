# Animesh Kumar

**Associate Product Manager 2 at Interview Kickstart.** At work I ship AI products and grow revenue programs. On my own time I build AI agents end to end, because the best way to judge an AI product decision is to have made it work yourself.

[LinkedIn](https://www.linkedin.com/in/ANI-IN/) · [LeetCode](https://leetcode.com/u/ANI-IN/) · [X](https://x.com/animeshkcm) · Open to AI PM and PM roles in Delhi NCR or remote

---

## Product work at Interview Kickstart

Joined as an APM Intern in May 2024, became APM1 in November 2024 and APM2 in November 2025.

| Product | What changed |
|---|---|
| **Sales Co-Pilot**, an AI assistant for the sales team | Lead conversion up **10%**, new customer onboarding time down **30%** |
| **Resume Analyzer**, an AI lead generation tool | Lead acquisition cost down **20%**, contributed to **$230K+** in revenue |
| **US and India masterclasses** | Contributed to **$1.7M+** in 2025 revenue |
| **India masterclass growth** (Jan to Oct 2026) | **$530K+** in revenue, quarterly revenue up about **35%** from Q1 to Q3 |
| **AI Launchpad**, a 2 day live event for new customers | **500+** attendees per cohort, **$25K+** in sales pipeline |

That work lives in company systems. Everything below is mine.

---

## What I build

### [Multi-Agent Customer Support](https://github.com/ANI-IN/Multi-Agent-Customer-Support) · 27 stars, 28 forks

**The problem.** A single chatbot answering customer questions either refuses anything about orders or makes up an answer that sounds right.

**What I built.** A support assistant for a music store in LangGraph. A supervisor agent sends each question to a catalog agent or an invoice agent. Facts come only from 9 SQL tools, never from the model's memory. The assistant verifies who the customer is before showing any account data, remembers their music preferences across sessions, and pauses for a human when it needs more information.

**Choices worth noting.** GPT-4o-mini at temperature 0, because support answers should be cheap and repeatable. 28 tests, CI on every push, Docker setup.

`Python` `LangGraph` `OpenAI` `SQLite` `Gradio`

### [Call Center Intelligence System](https://github.com/ANI-IN/Call-Center-Intelligence-System)

**The problem.** Quality teams review a small sample of calls by hand, so most compliance misses and coaching moments are never seen.

**What I built.** A pipeline that takes a call recording and returns a transcript, a summary and a quality score. Whisper transcribes the audio locally. The text is checked for prompt injection (22 patterns) and personal data is redacted before any model sees it. The model scores five weighted areas: problem resolution 30%, empathy 20%, compliance 20%, professionalism 15%, clarity 15%. The overall score is calculated in code rather than by the model, so the same call always gets the same total. Every step is written to an audit log.

**Choices worth noting.** It runs on GPT-4o (about $0.03 per call), Gemini 2.0 Flash or Llama 3.3 70B on Groq, so a team can trade quality for cost. 86 tests and CI.

`Python` `LangGraph` `Whisper` `OpenAI` `Gemini` `Groq`

### [AI Database Analyst](https://github.com/ANI-IN/AI-Database-Analyst)

**The problem.** People who need numbers from a database wait on someone who can write SQL.

**What I built.** Ask a question in plain English and get a chart and a short summary. The app first matches names in the question to real records with fuzzy search, then writes SQL against a Postgres star schema, then summarizes the result. The generated SQL is shown next to every answer so anyone can check it.

`Node.js` `PostgreSQL` `Llama 3.3 70B on Groq` `Chart.js`

### [Agentic AI Navigator](https://github.com/ANI-IN/agentic-navigator) · [Live](https://agentic-navigator-delta.vercel.app)

A free course that takes someone from "what is a token" to running multi-agent systems in production: 22 modules in 6 phases, with quizzes and notes. It runs entirely in the browser, with no signup.

`React` `Vite`

---

## Also built

| Project | What it does |
|---|---|
| [Grounded RAG Metrics Agent](https://github.com/ANI-IN/Grounded-Retrieval-Augmented-Metrics-Intelligence-Agent-with-n8n) | Answers business questions from documents using Pinecone and Cohere Rerank, and says so when the answer is not in them. Built in n8n. |
| [Multi-Agent Healthcare Assistant](https://github.com/ANI-IN/AI-Driven-Multi-Agent-Healthcare-System-with-n8n) | A coordinator agent hands off to diagnostics, hospital comparison and doctor booking agents. Built in n8n. |
| [Client Inquiry Responder](https://github.com/ANI-IN/Intelligent-Client-Inquiry-Response-System-with-n8n) | Replies to every new lead from a form within two minutes with a personalized email. Built in n8n. |
| [MediNotes Pro](https://github.com/ANI-IN/MediNotes-Pro---Full-Stack-AI-Healthcare-SaaS) | Turns a doctor's consultation notes into a structured summary, next steps and a patient email, streamed as it writes. |
| [Quick.ai](https://github.com/ANI-IN/Full-Stack-AI-SaaS-App) · [Live](https://saas-pi-silk.vercel.app/) | A content creation app with writing, image and resume review tools behind Free and Premium plans. |
| [Chat With Your CSV](https://github.com/ANI-IN/Hello-Agent) | Ask questions about one or more CSV files and get answers drawn from the data. |
| [MCP Chat CLI](https://github.com/ANI-IN/mcp-chat-cli) | A terminal chat with Claude that can read and edit documents through the Model Context Protocol. |

---

## Background

B.Tech in Computer Science, Graphic Era University (CGPA 8.99/10) · IElevate Award at Interview Kickstart (Q2 2025) · LeetCode Knight, 1,000+ problems solved
