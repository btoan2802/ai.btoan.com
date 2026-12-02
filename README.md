# 🚀 Btoan AI Studio — Distributed AI Coding Workspace & Multi-Modal Platform

> **Live Platform:** [https://ai.btoan.com](https://ai.btoan.com)  
> **Recognition:** Featured in **VnExpress Science Innovation Contest** (*"Btoan AI - Chatbot thông minh"*)  
> **Repository Note:** Core business logic and proprietary agent prompts are maintained in a private production repository. This repository hosts the public gateway, system architecture specifications, and engineering design decisions.

---

## 📌 Overview

**Btoan AI Studio** is a full-stack web platform and cloud-based AI IDE engineered with **ASP.NET Core**. Unlike basic API-wrapper chatbots, the system orchestrates autonomous **ReAct AI Agents**, **Retrieval-Augmented Generation (RAG)** over vector embeddings, real-time bidirectional workspace streaming, and isolated **Docker container sandboxes** for compiling and executing untrusted user code (C++, Python, Node.js) directly in the browser.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    Client["Web Client / Studio IDE<br/>(xterm.js PTY Terminal, Live Preview, Chat UI)"]
    Gateway["ASP.NET Core MVC & Web API<br/>(JWT / RBAC Auth, Workspace Controller)"]
    Hub["SignalR Workspace Hub<br/>(Real-time Token Streaming & PTY I/O)"]
    Agent["ReAct Agent & Reflection Dispatcher<br/>(Native Function Calling Engine)"]
    Broker["RabbitMQ + MassTransit<br/>(Async Task & Heavy Document Queue)"]
    VectorDB["Qdrant Vector DB<br/>(Semantic Search & RAG Context)"]
    Sandbox["Docker Engine API + cgroups Sandbox<br/>(Isolated C++ / Python / Node Runtime)"]
    Storage["SQL Server / MySQL & Redis<br/>(Session State, Chat History, File Metadata)"]

    Client <-->|HTTPS / REST| Gateway
    Client <-->|WebSockets| Hub
    Gateway --> Agent
    Hub <--> Agent
    Agent <-->|Vector Similarity| VectorDB
    Agent -->|Publish Job| Broker
    Broker -->|Consume Worker| Sandbox
    Hub <-->|Attach PTY Stream| Sandbox
    Gateway <--> Storage
```

---

## ⚙️ Core Technical Highlights

### 1. Autonomous ReAct Agent & Reflection Function Dispatcher
* Implemented a native function-calling execution loop (**Reason → Act → Observe**) without heavy third-party agent abstractions.
* Built a custom **C# Reflection Dispatcher** that automatically inspects method signatures, XML/attribute metadata, and JSON schemas to bind LLM tool calls directly to internal workspace actions (file manipulation, code execution, web retrieval).

### 2. Isolated Code Execution via Docker Engine API (`cgroups` Sandboxing)
* Integrated an interactive browser terminal powered by **xterm.js** connected to backend containers via **SignalR** bidirectional streams.
* Enforced strict container isolation for user-generated C++, Python, and JavaScript code:
  * **Network Isolation:** Disabled external network interfaces (`NetworkMode = "none"`) to prevent SSRF or outbound abuse.
  * **Resource Quotas:** Hard-capped CPU shares, memory limits (`MemorySwap`), and PID limits via Linux `cgroups` to mitigate fork bombs and infinite loops.
  * **Ephemeral Lifecycle:** Automatic container teardown and volume cleanup post-execution.

### 3. Event-Driven Processing & Semantic Memory
* **Asynchronous Messaging:** Leveraged **RabbitMQ** with **MassTransit** to decouple long-running workloads (document parsing, batch embedding generation, export rendering) from the main HTTP request thread.
* **Vector Search (RAG):** Indexed user documents and workspace context into **Qdrant Vector DB** for low-latency semantic retrieval during multi-turn coding sessions.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Core** | C#, .NET, ASP.NET Core MVC / Web API, Entity Framework Core |
| **Real-time & Messaging** | SignalR (WebSockets), RabbitMQ, MassTransit |
| **AI & Data** | Google Gemini API (Native Function Calling), Qdrant Vector DB, Redis, SQL Server / MySQL |
| **Infrastructure & Security** | Docker Engine API, Linux `cgroups`, Cloudflare Tunnel, JWT Bearer & RBAC |
| **Frontend Workspace** | TypeScript / JavaScript (ES6+), xterm.js, HTML5, CSS3, Bootstrap |

---

## 📐 Key Architecture Decision Records (ADRs)

* **Why SignalR over HTTP SSE for the IDE Workspace?**  
  While SSE suffices for unidirectional text streaming, the integrated terminal (`xterm.js`) requires low-latency **full-duplex** communication to forward keystrokes (`stdin`) and receive live compiler output (`stdout`/`stderr`) simultaneously.
* **Why Docker Engine API instead of CLI shelling (`Process.Start`)?**  
  Communicating directly with the Docker daemon socket provides programmatic lifecycle control, structured stream multiplexing, deterministic timeout cancellation (`CancellationToken`), and eliminates shell-injection attack surfaces.
