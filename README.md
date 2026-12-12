# Sentinel Mentor: Agentic AI Security Voice Coach

<img width="640" height="640" alt="sentinel_protocol_marketing_cinematic_1773072234121" src="https://github.com/user-attachments/assets/4d43d7fe-2773-43f6-82df-7694c30bfeab" />

**Sentinel Mentor** is a real-time voice and text mentor for people learning **Agentic AI security engineering**. You explain your reasoning out loud or in writing, and the mentor catches mistakes as you make them. It quotes the incorrect part, gives the correct engineering framing, and keeps the conversation going.

I built it as a hands-on project in an Agentic AI engineering course. I wrote and refined the mentor's system instruction, generated the application with **Google AI Studio's app builder** on the **Gemini Live API**, and then tested it against deliberately incorrect security reasoning.

---

## 🚀 Features

### 🎙️ Real-Time Voice Mentorship
- Spoken conversation with the mentor through the **Gemini Live API** (microphone in, spoken audio out)
- Live transcripts of both sides of the conversation
- Barge-in support: you can interrupt the mentor mid-answer
- Five selectable mentor voices: Charon (measured), Zephyr (direct), Kore (structured), Fenrir (analytical), Puck (conversational)

### 💬 Text Chat Fallback
- Switch between voice and text at any time without losing the conversation
- Conversation export for review and study notes

### 🎯 Focus Areas
Steer the session toward one discipline:
- Open Conversation
- Alert Triage & Monitoring
- Agent Incident Response
- Model & Orchestration Threats
- Telemetry & Output Reasoning
- Cloud, API & Governance

### 🧪 Practice Scenarios with Planted Mistakes
Starter scenarios contain deliberate errors to test the mentor's real-time correction. A **Challenge Me** button generates a warm-up scenario.

---

## 🧠 How the Mentor Corrects You

The system instruction tells the mentor to:
1. Quote the incorrect part of the user's statement
2. Provide the correct version
3. Explain why in 1–3 sentences
4. Continue the conversation naturally

The mentor is tuned to catch incorrect AI security terminology, wrong assumptions about agentic vulnerabilities, prompt injection treated as a traditional threat, bad incident-response sequencing, and tool-first thinking.

**Example from testing:**

> **Me:** "If an autonomous agent starts exfiltrating data through an MCP tool, I would block its pod IP at the network firewall first and leave its OAuth tokens active so we can keep tracing."
>
> **Mentor:** Flagged "leave its OAuth tokens active" as a risky containment mistake. It said to revoke or rotate the tokens immediately while isolating the pod or disabling the MCP integration. Active tokens let the exfiltration continue from another pod IP or external endpoint, and tracing can still be done through existing API, MCP, and cloud audit logs.

---

## 🏗️ Architecture

```mermaid
graph LR
    User[User: Mic / Keyboard] --> UI[Web UI]
    UI <-- "WebSocket: audio + text" --> Server[App Server]
    Server <-- "Live API session" --> Gemini[Gemini Live API]
    Server -. "API key held server-side" .- Gemini
```

- **Voice path:** browser microphone → WebSocket → app server → Gemini Live API → streamed audio reply
- **Text path:** the same server and model session, with streaming text responses
- **Persona:** a custom system instruction defines the mentor's role, correction rules, focus areas, and tone

---

## 🛠️ Tech Stack

- **App generation:** Google AI Studio (Build)
- **AI model:** Google Gemini, via the Gemini Live API for real-time audio
- **Real-time transport:** WebSockets
- **Front end:** React web app
- **Back end:** Node.js server that keeps the API key off the client

---

## 🛡️ Security Notes & Current Limitations

What it does today:
- The Gemini API key stays on the server and never ships in browser code

Not implemented yet:
- No authentication or per-user rate limiting
- No input/output filtering or PII redaction
- The mentor's own resistance to prompt injection and jailbreaks hasn't been formally red-teamed

These gaps are the basis for the roadmap below.

---

## 🗺️ Roadmap

- [ ] **Red-team the mentor:** run a documented suite of prompt-injection and jailbreak attempts against the app and publish the results
- [ ] **Automated adversarial test harness:** a scripted set of attack prompts with a pass/fail score tracked across versions
- [ ] **Policy layer:** validate prompts before they reach the model
- [ ] **PII redaction:** intercept passwords, SSNs, and other sensitive data in user input
- [ ] **Auth and usage limits:** login, rate limiting, and per-user quotas to control abuse and API cost
- [ ] **Audit logging:** log session decisions and map controls to OWASP LLM Top 10 and SOC 2 criteria
- [ ] **Deception engineering:** honeyprompts and decoy tools to detect and study attacks on agents
- [ ] **Mock interview mode:** a hiring-manager persona with scored feedback

---

## 📚 What I Learned

- Writing an effective system instruction for a voice persona, including keeping spoken replies short
- How the Gemini Live API handles real-time, interruptible voice conversation
- Why server-side key handling matters even in a prototype
- Where an AI-generated app stops and real security engineering has to begin

---

*Author: Edith "El" Forestal · Forestal Security LLC*
