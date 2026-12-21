# Study Helper MCP Agent — Academic Companion, Math Verifier & Time-Blocking Platform

> **Project Status:** Personal Build (November – December 2026) — Private source code; public architecture and technical walkthrough showcase.

Study Helper MCP Agent is a local-first academic assistant built for a university engineering student enrolled in 10 STEM and engineering courses. It combines a Python FastAPI backend, a **zero-dependency 24-tool Model Context Protocol (MCP) stdio server**, Moodle 4.5 and StarPlan (SPLAN) timetable parsers, a batch PDF-to-Markdown conversion pipeline across 160+ course documents, an AST-sandboxed **SymPy** math verification and **Typst** PDF solution compiler, a live **Google Calendar OAuth 2.0** time-blocking engine, a **WhatsApp** webhook adapter with local Ollama Qwen fallback, and a **Next.js 15** tri-pane study UI.

---

## Author's Role

**Abdur Rahman** architected the modular backend and 24-tool MCP server, directed AI-assisted implementation under strict layer-dependency and `<= 300`-line file rules, debugged Moodle 4.5 / StarPlan DOM quirks, JSON-RPC stdio framing corruption, and Matplotlib/SymPy math edge cases, and verified components with automated unit and UI tests.

---

## High-Level Architecture

```mermaid
flowchart LR
    subgraph Sources["University & External Sources"]
        M["Moodle 4.5 LMS\n(AJAX + HTML + Files)"]
        SP["StarPlan (SPLAN)\n(CSV / iCal / Weekly HTML)"]
        GC["Google Calendar API\n(OAuth 2.0)"]
    end

    subgraph Core["Python FastAPI Backend + SQLite WAL (16 Tables)"]
        SYNC["Moodle Sync & 4-Detector\nDeadline Extractor"]
        ING["PDF-to-Markdown + MathType PUA\n+ Vision Math Transcriber"]
        SOLV["SymPy AST Sandbox (SEC-02)\n+ Typst / pdftex Compiler"]
        TB["Interval Time-Blocking Engine\n(Europe/Berlin)"]
        MEM["EWMA Student Mastery &\nConfusion Memory"]
        DB[("SQLite WAL\n(16 Tables)")]
        MD[("Local Markdown Library\n(180 Converted Notes)")]
    end

    subgraph Interfaces["Omnichannel Interfaces"]
        MCP["24-Tool MCP Stdio Server\n(JSON-RPC 2.0)"]
        WA["WhatsApp Adapter (WAHA / Meta)\n+ Ollama Qwen Fallback"]
        WEB["Next.js 15 Tri-Pane UI\n(PDF | Solution | Tutor Chat)"]
    end

    Sources --> Core
    SYNC --> DB
    ING --> MD
    SOLV --> DB
    TB --> GC
    MEM --> DB
    Core --> Interfaces
```

---

## Implemented vs. Planned Status (Honest Scope)

To avoid overstating incomplete components, the table below separates what is implemented and verified in code from what remains stubbed or planned:

| Subsystem | Status | Verified Implementation Details |
| :--- | :--- | :--- |
| **24-Tool MCP Stdio Server** | **Implemented** | Zero-dependency JSON-RPC 2.0 server (`server.py`) with `_real_stdout` isolation and `redirect_stdout(sys.stderr)` protection. |
| **Moodle 4.5 & StarPlan Parsers** | **Implemented** | Dual-path Moodle auth/sync (10 courses, SHA-256 + pre-download cache, bilingual EN/DE DOM, semester cutoff gate) + StarPlan parser (`247+` sessions, lab subgroups, room shifts, cancellations, natural-language date parser). |
| **Batch PDF-to-Markdown Pipeline** | **Implemented** | Converts `160+` course documents (`180` `.md` files) via `pymupdf4llm`, `MATHTYPE_PUA_MAP` (`U+F000..U+F0FF`), and on-demand Vision LLM transcription for vector radicals/modulus bars. |
| **SymPy Verifier & Typst Compiler** | **Implemented** | AST-whitelisted `safe_sympify` (`SEC-02`), domain-restricted root filtering, Matplotlib plots, and `<50ms` Typst (`typst==0.15.0`) + `/usr/bin/pdftex` PDF solution compilation. |
| **Google Calendar Time-Blocking** | **Implemented** | Live OAuth 2.0 client with silent token refresh, secondary academic calendar management, and deterministic `Europe/Berlin` interval inversion (`08:00–22:00`, protected lunch `12:30–13:30`). |
| **WhatsApp Adapter + Ollama Fallback** | **Implemented** | Dual WAHA / Meta Cloud API webhook client, 3-tier math renderer (Unicode inline, KaTeX PNG cards, PDF attachments), and local Ollama Qwen fallback. |
| **Next.js 15 Tri-Pane Study UI** | **Implemented** | Synchronized Original PDF, Spoiler-Shield Solution, and Tutor Chat panes + Exam Countdown & Deadline Kanban (**14 passing Vitest tests**, `tsc` & `next build` clean). |
| **Backend Automated Verification** | **Implemented** | **168 unit tests** across 28 test files (`pytest`), `0` `ruff` errors, `0` `mypy` errors, automated architecture DAG & `<= 300`-line file boundary checks. |
| **Vector RAG (`sqlite-vec` / RRF)** | **Planned (Stub)** | `backend/app/rag/__init__.py` is currently a module stub. Note lookup (`search_notes`) uses **tokenized keyword search** over local Markdown files with heading extraction, not vector embeddings. |
| **In-Process `APScheduler` Dispatch** | **Planned** | The pure-functional escalation state machine (`T-7d`, `T-3d`, `T-24h`, quiet hours) and 4-detector deadline extractor are implemented and tested, but an active in-process `APScheduler` loop is not wired into FastAPI; recurring reminders are currently triggered externally via agent cron jobs or on-demand tool calls. |

---

## Showcase Documentation

- [**System Architecture (`docs/ARCHITECTURE.md`)**](docs/ARCHITECTURE.md) — Clean Architecture DAG, 24 MCP tools, SQLite schema, security boundaries (`SEC-01`/`SEC-02`), math verification pipeline, and interval time-blocking math.
- [**Engineering Walkthrough (`docs/WALKTHROUGH.md`)**](docs/WALKTHROUGH.md) — End-to-end study workflows, Moodle 4.5 / MathType / stdio debugging lessons, and verification evidence.

---

*Note: This repository contains architecture and walkthrough documentation only. Source code, student credentials, OAuth tokens, course PDFs, and local databases remain private.*
