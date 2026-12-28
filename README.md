<div align="center">

# Abdelrahman Helal

### Applied AI Engineer · production LLM agents, computer vision and data systems

I build AI systems that a company's staff rely on every day, and I spend most of my time on what happens after the demo.

[**Portfolio**](https://abdalrahmanhelal.github.io/) · [Projects](https://abdalrahmanhelal.github.io/projects.html) · [Work with me](https://abdalrahmanhelal.github.io/services.html)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdalrahman--elsayed-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdalrahman-elsayed/)
![Location](https://img.shields.io/badge/Based%20in-Cairo%2C%20Egypt-555?style=flat-square)
![Languages](https://img.shields.io/badge/Works%20in-English%20%7C%20Arabic-555?style=flat-square)

</div>

---

## At a glance

| | |
| --- | --- |
| **566 cameras** | watched by my vision pipeline, about **230,000 observations a month** reduced to **~9 verified alerts a day** |
| **0.73 → 0.045** | false-positive rate of a water-leak detector I fine-tuned on 2,051 site frames and 1,258 hard negatives |
| **3 AI analysts** | sales, payments and procurement, answering staff by email with full PDF reports |
| **73 daily checks** | that find data and process problems every morning, with no model call |
| **2,574 tests** | behind a 35,000-line bilingual legal assistant |
| **2 years** | of AI in production, from intern to AI Developer |

---

## What I've built

> These systems run inside the company, so their code is private. Each one is my own work unless noted.

### 📊 AI email analysts

Staff email a question the way they would write to a colleague, in English or Arabic, often from their phone. A few minutes later they get a short answer and a full PDF report with tables, charts and items to follow up.

```mermaid
flowchart LR
    A["Staff email<br/>English or Arabic"] --> B{"Access<br/>checked in code"}
    B -->|allowed| C["LLM agent<br/>read-only Power BI queries"]
    C --> D["PDF report<br/>built from saved results"]
    D --> E{"Reviewer model<br/>asked vs. answered,<br/>leaks, jargon"}
    E -->|gap found| C
    E -->|passes| F["Reply in the thread"]
```

- **Every figure comes from a saved query result**, never from the model's own wording.
- **A reviewer model** reads the whole report and its charts before anything is sent, and compares it with what was asked.
- **73 daily checks** written as DAX, run with no model call, each finding saying what is wrong, why it matters and who should act.
- **Learning from corrections:** when staff correct an analyst, the correction becomes a proposed rule that two people approve.
- **A privacy layer for customer data:** names reach the model only as keyed codes, and real names appear only in the final email.
- **Video answers**, a **spend guard** that caps paid calls per hour, a **Teams assistant** for payment lookups, a **chat analyst** for finance staff, and an **SAP invoice monitor** that checks each vendor's postings against its own history every 15 minutes.

*Part of a four-person platform for AI "digital employees" (eight in production). The analysts and everything listed above are my part.*

### 📹 Camera inspection

```mermaid
flowchart LR
    A["566 cameras<br/>5 sites"] --> B["3 YOLO detectors<br/>56 ms per frame"]
    B --> C["Must hold in<br/>3 of 4 samples"]
    C --> D["Local VLM check<br/>Qwen2.5-VL 7B"]
    D --> E["~9 urgent alerts a day<br/>in Arabic"]
```

- The vision-language model runs **locally**, so camera images never leave the network.
- On held-out cameras the leak detector reached **0.87 precision**, but only **0.26** in production. Every test camera had seen water before; most real ones rarely do. Finding and fixing that gap taught me more than the model itself.
- Feeds a facility-monitoring agent that reports cases with pictures and daily findings.

### ⚖️ Legal assistant

```mermaid
flowchart LR
    A["Contract<br/>Arabic or English"] --> B["LLM locates<br/>the relevant text"]
    B --> C["Deterministic code<br/>writes every value"]
    C --> D["Verifier checks<br/>the finished file"]
    D --> E["Word tracked changes"]
```

- **The model only finds; code decides.** Every value in the output is written and verified by code.
- About **35,000 lines of Python** and **2,574 automated tests**.
- Replaying real requests found two serious defects that every test had missed, because the tests checked the plan and not the finished file. Now the finished file is checked too.

### 📨 SAP email agent

Sales admins create, change and reject SAP offers and contracts by plain email.

- Microsoft Graph **webhooks** with a **catch-up sweep** for notifications Graph never sent.
- **Ignores spoofed senders** by checking how Exchange authenticated each message.
- **Never sends a request twice:** after a failure it reads the record back before retrying.
- Parses fixed formats with rules and uses an LLM only for free text; asks for missing codes instead of guessing them.

### 📞 Call-recording pipeline

Moves call recordings from the phone system to a speech-analytics service, with customer details looked up in SAP, and backfills any calls missed during an outage.

---

## Public repositories

| Repository | What it shows |
| --- | --- |
| [**email-agent-guardrails**](https://github.com/AbdalrahmanHelal/email-agent-guardrails) | An analyst agent with SQL and Python answers email over business data, and the model never decides who may see what: access decided in code before any model reads the email, closed tables refused at three layers, an injected instruction blocked with nothing sent, every reply checked before it leaves. 113 tests, 38 of 38 planted mistakes caught. |
| [**llm-privacy-gateway**](https://github.com/AbdalrahmanHelal/llm-privacy-gateway) | A gateway between AI agents and LLM providers: names, phones, national IDs and IBANs leave as stable codes and come back as real values, even in streamed answers. Arabic-aware, fail-closed, with a planted-mistakes harness that proves the tests catch real bugs. |
| [**contract-redline-engine**](https://github.com/AbdalrahmanHelal/contract-redline-engine) | The model proposes, the code decides: safe Word tracked changes, an Arabic/English consistency check, and a negotiation playbook learned from past redlines with a precedent behind every edit. Fictional contracts. |
| [**egypt-real-estate-agent**](https://github.com/AbdalrahmanHelal/egypt-real-estate-agent) | Hybrid RAG + MCP agent: 13 MCP tools, ChromaDB search, competitor benchmarking for any developer, charts, RAGAS evaluation, CI tests. Synthetic data. |
| [**invoice-anomaly-monitoring**](https://github.com/AbdalrahmanHelal/invoice-anomaly-monitoring) | Each vendor judged against its own history, with false-positive suppression and alert de-duplication. Streamlit review UI. Synthetic data. |

🚧 **Coming next:** an open version of the camera pipeline.

---

## How I work

- **A rule a model is free to ignore is only a suggestion.** Permissions, approvals and what may be sent are decided in code.
- **Measure before shipping.** A safeguard that blocks correct work gets switched off, so every one is measured on real data first.
- **The model proposes, code decides.** Wherever a value must be right, deterministic code writes and checks it.
- **Built with AI coding agents** (Claude Code), from written specs, with tests first.

---

## Tools

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,pytorch,docker,linux,githubactions,mongodb,redis,postgres,azure" alt="Python, FastAPI, PyTorch, Docker, Linux, GitHub Actions, MongoDB, Redis, PostgreSQL, Azure" />
</p>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![YOLO](https://img.shields.io/badge/YOLO-00FFFF?style=flat-square)
![Qwen-VL](https://img.shields.io/badge/Qwen--VL-6E3FF3?style=flat-square)
![Power BI / DAX](https://img.shields.io/badge/Power%20BI%20%2F%20DAX-F2C811?style=flat-square)
![SAP OData](https://img.shields.io/badge/SAP%20OData-0FAAFF?style=flat-square)
![Microsoft Graph](https://img.shields.io/badge/Microsoft%20Graph-0078D4?style=flat-square)
![Langfuse](https://img.shields.io/badge/Langfuse-111?style=flat-square)
![RAGAS](https://img.shields.io/badge/RAGAS-444?style=flat-square)

---

<div align="center">

**Let's talk** about AI systems that have to work on Monday morning, not just in the demo.

[Email](mailto:abdalrahman.elsayed55@gmail.com) · [LinkedIn](https://www.linkedin.com/in/abdalrahman-elsayed/)

</div>
