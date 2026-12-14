<img src="assets/header-v3.svg" alt="Animesh Kumar, AI Product Manager and builder of AI agents" width="100%">

<p align="center">
  <a href="https://www.linkedin.com/in/ANI-IN/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/ANI-IN/"><b>LeetCode</b></a> &nbsp;·&nbsp;
  <a href="https://x.com/animeshkcm"><b>X</b></a> &nbsp;·&nbsp;
  Open to AI PM and PM roles in Delhi NCR or remote
</p>

At work I ship AI products and grow revenue programs. On my own time I build AI agents end to end, because the best way to judge an AI product decision is to have made it work yourself.

## Product work at Interview Kickstart

Joined as an APM Intern in May 2024, became APM1 in November 2024 and APM2 in November 2025.

| Work | Result |
|---|---|
| **3 AI systems shipped to production** (Sep to Dec 2026): a team knowledge base, automated instructor scheduling and an AI video pipeline | About **20 hours** of manual work saved every week |
| **Masterclasses**, the company's main top-of-funnel channel | **22 sessions** in three months, about **$160K** in revenue at **3.9x** return on ad spend. **$1.7M+** contributed in 2025 |
| **Corporate AI training** for 3 business clients, built in-house | **4.97/5** rating, NPS **89**, assessment scores up from **49% to 88%** on the flagship cohort |
| **Agentic AI curriculum**: two new modules, [Loop Engineering](https://github.com/ANI-IN/loop-engineering) and [Harness Engineering](https://github.com/ANI-IN/harness-engineering-session) | **4.62/5** across 211 live sessions |
| **Resume Analyzer**, an AI lead generation tool | Lead acquisition cost down **20%**, contributed to **$230K+** in revenue |

That work lives in company systems. Everything below is mine.

## What I build

### [Multi-Agent Customer Support](https://github.com/ANI-IN/Multi-Agent-Customer-Support) &nbsp;<sub>27 stars · 28 forks</sub>

<img src="assets/macs-architecture.svg" alt="Customer question, identity check, supervisor agent, then catalog or invoice agent" width="100%">

**Problem.** A single chatbot answering customer questions either refuses anything about orders or makes up an answer that sounds right.

**What I built.** A support assistant for a music store in LangGraph. A supervisor agent sends each question to a catalog agent or an invoice agent, and facts come only from 9 SQL tools, never from the model's memory. It verifies the customer before showing account data, remembers their music preferences across sessions, and pauses for a human when it needs more information.

**Choices.** GPT-4o-mini at temperature 0, so answers are cheap and repeatable. 28 tests, CI on every push, Docker setup.

`Python` `LangGraph` `OpenAI` `SQLite` `Gradio`

### [Call Center Intelligence System](https://github.com/ANI-IN/Call-Center-Intelligence-System)

<img src="assets/ccis-pipeline.svg" alt="Call audio, Whisper transcription, injection check, PII redaction, summary and quality score" width="100%">

**Problem.** Quality teams review a small sample of calls by hand, so most compliance misses and coaching moments are never seen.

**What I built.** A pipeline that turns a call recording into a transcript, a summary and a quality score across five weighted areas: problem resolution 30%, empathy 20%, compliance 20%, professionalism 15%, clarity 15%. Prompt injection is checked and personal data is redacted before any model sees the text.

**Choices.** The overall score is calculated in code, so the same call always gets the same total. Runs on GPT-4o (about $0.03 per call), Gemini 2.0 Flash or Llama 3.3 70B on Groq, so a team can trade quality for cost. 86 tests and CI.

`Python` `LangGraph` `Whisper` `OpenAI` `Gemini` `Groq`

<table>
<tr>
<td width="50%" valign="top">

### [Agentic AI Navigator](https://github.com/ANI-IN/agentic-navigator)

<a href="https://agentic-navigator-delta.vercel.app"><img src="assets/agentic-navigator.png" alt="Agentic AI Navigator, module 1" width="100%"></a>

A free course from "what is a token" to multi-agent systems in production: 22 modules in 6 phases, with quizzes and notes. Runs in the browser, no signup.

**[Open the live app](https://agentic-navigator-delta.vercel.app)**

`React` `Vite`

</td>
<td width="50%" valign="top">

### [Short Video Maker](https://github.com/ANI-IN/short-video-maker)

Make finished videos on your own computer by talking to Claude Code. One command turns a script into a narrated, captioned MP4. Cuts a 6 hour manual edit to about 15 minutes of review.

1. Reels and Shorts (9:16) with an ElevenLabs voice, one of 30 animated styles, word by word captions and music.
2. Product ads and 3D shots (16:9) built as code and rendered to 4K, with no AI video or image generator.
3. An automatic quality check before the video is saved.

`Claude Code` `Remotion` `ElevenLabs` `FFmpeg` `Blender`

</td>
</tr>
</table>

## Also built

| Project | What it does |
|---|---|
| [Grounded RAG Metrics Agent](https://github.com/ANI-IN/Grounded-Retrieval-Augmented-Metrics-Intelligence-Agent-with-n8n) | Answers business questions from documents using Pinecone and Cohere Rerank, and says so when the answer is not in them. Built in n8n. |
| [Multi-Agent Healthcare Assistant](https://github.com/ANI-IN/AI-Driven-Multi-Agent-Healthcare-System-with-n8n) | A coordinator agent hands off to diagnostics, hospital comparison and doctor booking agents. Built in n8n. |
| [Client Inquiry Responder](https://github.com/ANI-IN/Intelligent-Client-Inquiry-Response-System-with-n8n) | Replies to every new lead from a form within two minutes with a personalized email. Built in n8n. |
| [MediNotes Pro](https://github.com/ANI-IN/MediNotes-Pro---Full-Stack-AI-Healthcare-SaaS) | Turns a doctor's consultation notes into a structured summary, next steps and a patient email, streamed as it writes. |
| [Multi-Agent Creative Studio](https://github.com/ANI-IN/Multi-Agent-Creative-Studio) · [Live](https://ani-in.github.io/Multi-Agent-Creative-Studio/) | Turns one campaign idea into a complete Instagram campaign through six agents working together. A hands-on codelab on Google ADK, A2A and MCP. |
| [MCP Chat CLI](https://github.com/ANI-IN/mcp-chat-cli) | A terminal chat with Claude that can read and edit documents through the Model Context Protocol. |

## Background

B.Tech in Computer Science, Graphic Era University (CGPA 8.99/10) · IElevate Award at Interview Kickstart (Q2 2025) · LeetCode Knight, 1,000+ problems solved
