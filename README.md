<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
    <img alt="REZUMAI" src="./banner-light.svg" width="700">
  </picture>
</div>


<p align="center">
  <img src="https://img.shields.io/badge/Status-Private_Source-000000?logo=github" alt="Private Source Status">
  <img src="https://img.shields.io/badge/License-Proprietary-D32F2F?logo=adguard&logoColor=white" alt="License">
  <img src="https://img.shields.io/badge/Cloud-Vercel-000000?logo=vercel" alt="Vercel Deployment">
</p>
<p align="center">
  <strong>AGENTIC AI ARCHITECTURE & RESUME INTELLIGENCE SHOWCASE</strong><br>
  <em>High-Fidelity Technical Showcase of the RezumAI Agentic Intelligence Platform</em>
</p>

<p align="center">
  Proprietary source and agentic reasoning logic are maintained in a <strong>private repository</strong>.<br>
  <em>Technical review access is granted to verified recruiters and hiring managers upon request.</em>
</p>
<p align="center">
  <a href="https://rezumai-amber.vercel.app"><strong>Live Demo</strong></a> • 
  <a href="mailto:hello@rajaharis.com"><strong>Request Code Access</strong></a> •
  <a href="https://www.rajaharis.com"><strong>Portfolio</strong></a>
</p>

---

<p align="center">
  <strong>Your High-Fidelity AI Career Copilot.</strong><br>
  Diagnose skill gaps, calibrate with job requirements, and optimize resumes via agentic reasoning.
</p>

<p align="center">
  <img src="./REZUMAI.png" width="850" alt="AskMyDocs User Interface Preview" style="max-width: 100%;">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15.5.14-000000?logo=nextdotjs" alt="Next.js">
  <img src="https://img.shields.io/badge/React-19.0.0-61DAFB?logo=react" alt="React">
  <img src="https://img.shields.io/badge/Groq-Llama_3.3_70B-f55036?logo=groq" alt="Groq">
  <img src="https://img.shields.io/badge/Tailwind-3.4.6-38B2AC?logo=tailwindcss" alt="Tailwind">
  <img src="https://img.shields.io/badge/TypeScript-5.5.3-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
</p>

---

## Overview

**REZUMAI** is a high-fidelity, stateless agentic inference engine engineered to optimize career documentation via multi-pass analysis. By architecting an **Agentic RAG pipeline** powered by **Llama 3.3 70B (via Groq)**, it deconstructs job descriptions and resumes to identify semantic misalignments with 100% technical honesty.

Unlike standard single-shot LLM applications, REZUMAI implements a **Self-Reflection Loop** that critiques its own scoring and analysis before finalizing results. Every internal decision—from chunking strategies to refinement reasons—is streamed in real-time via **NDJSON Events**, providing users with a "Glass Box" view of the AI's complex reasoning process.

---

## 🏗 Architecture

```mermaid
flowchart TD
    %% Base Runtime Layer
    User["👤 User (Client)"]
    
    subgraph UI ["<b>Next.js Frontend (app/)</b>"]
        direction TB
        Workspace["<b>Analyze Workspace</b><br/>React 19 + NDJSON Decoder"]
        Traces["<b>Real-time Traces</b><br/>Agent Lifecycle Visualization"]
    end

    subgraph API ["<b>Streaming Layer (api/analyze/)</b>"]
        direction TB
        Route["<b>POST /api/analyze</b><br/>Node.js Runtime (TextEncoder)"]
        Encoder["<b>NDJSON Streamer</b><br/>ReadableStream Lifecycle"]
    end

    subgraph Agent ["<b>Agentic Engine (lib/agent/)</b>"]
        direction TB
        Orchestrator["<b>runAgent Orchestrator</b><br/>Event-Based State Machine"]
        
        subgraph Loop ["<b>Intelligence Loop (Self-Reflection)</b>"]
            direction TB
            Initial["<b>Initial Analysis</b><br/>First-pass Extraction"]
            Reflect["<b>Self-Critique Pass</b><br/>Feedback & Bias Check"]
            Refine["<b>Dynamic Refinement</b><br/>STAR Rewrite Polish"]
            
            Initial --> Reflect --> Refine
            Refine -- "shouldRefine: true" --> Initial
        end
    end

    subgraph RAG ["<b>Intelligent RAG (lib/rag/)</b>"]
        direction LR
        Chunker["<b>Semantic Chunker</b><br/>Contextual Segmentation"]
        Retriever["<b>TF-Retriever</b><br/>Keyword-based Alignment"]
        Similarity["<b>TF-Cosine Vector Math</b><br/>Distance Calculation"]
    end

    subgraph LLM ["<b>Inference Engine</b>"]
        Groq["<b>Groq Cloud LPU</b><br/>Llama 3.3 70B (Versatile)"]
    end

    %% Flow Dynamics
    User <==> Workspace
    Workspace <==>|"NDJSON (Streaming)"| Route
    Route <--> Encoder
    Encoder <--> Orchestrator
    
    Orchestrator <--> Loop
    Loop <--> RAG
    Loop <--> Groq
    
    %% Real-time Traces
    Refine -->|"NDJSON Events"| Traces
    Traces --> Workspace

    %% Styling
    classDef brandNode fill:#0071e3,color:#fff,stroke:#005bb5,stroke-width:1px;
    class Workspace,Route,Orchestrator,Groq,Traces brandNode;
    
    linkStyle 1,7,11 stroke:#0071e3,stroke-width:2px;
```

### The 1:1 Production Pipeline:

1.  **Requirement Extraction**: Utilizing **Llama 3.3 70B** to deconstruct job descriptions into structured JSON models (roleTitle, technical skills, and behavioral summary).
2.  **Agentic Loop (Self-Reflection)**: The core logic executes a multi-pass while-loop (max 3 iterations).
    - **RAG Scoring**: The resume is split into semantic **Chunks**, and a **TF-Retriever** identifies the top 5 most relevant sections for every requirement.
    - **Skill Overlap**: A custom similarity engine calculates a blended match score (70% LLM intuition + 30% technical skin-overlap).
    - **Quality Pass**: The `selfReflect` module critiques the analysis for depth and actionable patterns. If refinement is needed, the next loop is updated with specific `focusAreas`.
3.  **Real-Time NDJSON Streaming**: Every internal event (e.g., `Refinement needed`, `Chunking resume`) is instantly emitted via a native **ReadableStream**, providing total transparency.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **Agentic Loop** | Autonomous self-reflection to ensure high-fidelity analysis |
| **NDJSON Streaming** | Instant visual "Thought Stream" of the agent's internal reasoning |
| **STAR Method** | Automatic bullet point rewriting optimized for Situation/Task/Action/Result |
| **Blended Fit Score** | Balanced logic: 70% LLM intuition + 30% Skill Overlap precision |
| **Skill Gap Mapping** | Precise identification of technical and soft skill deficits |
| **Semantic Chunker** | Intelligent parsing of multi-page documents local to the runtime |
| **High-Res Branding** | Premium typography and canonical Lucide Zap iconography |

---

## 🗂 Project Structure

```
rezumai/
├── app/
│   ├── analyze/
│   │   └── page.tsx            # Real-time analysis workspace UI
│   ├── api/
│   │   └── analyze/
│   │       └── route.ts        # Streaming NDJSON API handler
│   ├── globals.css
│   ├── layout.tsx              # Root layout with Syne/DM Sans fonts
│   └── page.tsx                # High-conversion landing page
├── components/
│   ├── AgentStream.tsx         # Real-time agent reasoning visualization
│   ├── ResultPanel.tsx         # Interactive analysis & STAR rewrite display
│   ├── InputPanel.tsx          # Resume/JD ingestion & validation
│   ├── Hero.tsx                # Dynamic interactive hero section
│   ├── Navbar.tsx              # Sticky brand navigation
│   ├── Architecture.tsx        # Visual agentic pipeline engine
│   ├── Privacy.tsx             # Stateless zero-retention documentation
│   ├── Preview.tsx             # Simulated terminal reasoning demo
│   ├── Features.tsx            # Multi-pass RAG feature grid
│   ├── HowItWorks.tsx          # Step-by-step logic visualization
│   ├── Value.tsx               # Technical differentiator & fit logic
│   ├── Founder.tsx             # Social proof & founder bio
│   ├── CTA.tsx                 # High-impact conversion funnel
│   └── Footer.tsx              # Minimalist brand footer
├── lib/
│   ├── agent/
│   │   ├── agent.ts            # Core Groq orchestration & streaming ops
│   │   └── selfReflection.ts   # Multi-pass agentic quality review logic
│   ├── rag/
│   │   ├── chunker.ts          # Intelligent document segmenting
│   │   └── retriever.ts        # Vector similarity & context retrieval
│   └── utils/
│       └── similarity.ts       # TF-based cosine similarity scoring
├── tailwind.config.ts          # Custom design system tokens
└── next.config.ts              # Next.js optimization configuration
├── LICENSE
├── README.md
```

---

## Tech Stack

### Core Framework & UI
| Tech | Version | Role |
|------|---------|------|
| **Next.js** | 15.5.14 | Full-stack Framework (App Router + Server Actions) |
| **React** | 19.0.0 | Concurrent Mode UI Rendering |
| **Tailwind CSS** | 3.4.6 | Utility-first Glassmorphic Styling |
| **TypeScript** | 5.5.3 | Type-safe Enterprise Architecture |
| **Lucide React** | 0.400.0 | Consistent Iconography |
| **Clsx / TW-Merge**| 2.1.1 | Performance-optimized Class Merging |

### AI & Logic Layer
| Tech | Version | Role |
|------|---------|------|
| **Groq SDK** | 0.7.0 | High-speed LLM Inference Orchestration |
| **Llama 3.3 70B** | Latest | Agentic Reasoning & STAR-method Analysis |
| **NDJSON** | Native | Real-time Streaming Event Architecture |
| **Custom RAG** | Local | TF-based Cosine Similarity & Chunking Logic |
| **Node.js** | 24.11.1 | Secure Serverless Runtime Environment |

---

## 🚀 Technical Implementation Context
*Verified exhibition of RezumAI's current architectural state*

- **First Token (TTFT)**: ~150ms via Groq edge nodes (Low-latency).
- **Stateless Architecture**: Engineered as a stateless processing engine for high performance and ephemeral security; no data is persisted beyond the active session.
- **Agentic Loop Count**: Multi-pass agentic loop fixed at [Iteration Max: 3] for optimal complexity-to-latency ratio.
- **RAG Methodology**: Utilizing local TF-based retrieval to provide semantic context without external database dependency.

---

## Engineering Decisions

- **Stateless Design Pattern**: To increase processing speed and eliminate the need for centralized user databases, REZUMAI uses an in-memory stateless architecture. This makes it a high-performance "Analyze-and-Exhaust" utility.
- **NDJSON Stream Architecture**: Traditional JSON responses feel slow. By streaming NDJSON, we provide instant visual feedback of the "Agentic Reasoning" as it happens, improving perceived user experience.
- **Agentic Self-Reflection Pass**: Single-pass prompts often hallucinate match rates. We implemented a secondary "Reflection Pass" where the agent reviews its own analysis for biases or inaccuracies before finalizing.
- **Blended Scoring System**: Black-box scores are avoided by combining TF-based vector similarity (technical match) with LLM reasoning (soft-skill match), resulting in a more transparent fit score.

---

## License

**Proprietary — All Rights Reserved.**
Copyright © 2026 Raja Haris. Access is granted exclusively for technical evaluation and recruitment review. All other uses are strictly prohibited. See [LICENSE](./LICENSE).

---

<p align="center">
  <br />
  <img src="https://img.shields.io/badge/Architect-Raja%20Haris-0071e3?style=for-the-badge&logo=github&logoColor=white" alt="Architect: Raja Haris">
  <br />
  <a href="mailto:hello@rajaharis.com"><strong>Email Inquiry</strong></a> • 
  <a href="https://www.rajaharis.com"><strong>Official Portfolio</strong></a> 
</p>
