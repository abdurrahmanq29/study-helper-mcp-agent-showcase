# Study Helper MCP Agent — System Architecture

This document describes the layered architecture, 24-tool MCP stdio server, symbolic math verification pipeline, deterministic time-blocking engine, and security controls of Study Helper MCP Agent.

---

## 1. Layered Clean Architecture & Module Boundaries

The Python 3.12 backend follows a strict **Functional Core, Imperative Shell** layout with an enforced Dependency DAG (`backend/tests/unit/test_architecture_boundaries.py`) and a hard `<= 300`-line limit per Python module:

| Layer | Package(s) | Responsibilities |
| :--- | :--- | :--- |
| **Layer 1 (Core)** | `app/core/` | Config, SQLite WAL database (`16` tables), `Argon2id` + `AES-256-GCM` credential vault, structured logging with secret redaction, local Ollama Qwen client (`llm.py`). |
| **Layer 2 (Ingestion)** | `app/moodle/`, `app/ingestion/` | Moodle 4.5 auth/session/sync/parsers, StarPlan (SPLAN) client & parser, PDF coordinate timetable fallback, `pymupdf4llm` batch Markdown converter, `MATHTYPE_PUA_MAP`, Vision math transcriber. |
| **Layer 3 (Domain)** | `app/solver/`, `app/memory/`, `app/rag/` *(stub)* | `safe_sympify` AST validator (`SEC-02`), SymPy verifier, answer parser, Typst/pdftex solution compiler, EWMA student mastery/confusion memory (`memory/service.py`). *(Note: `rag/` is an unimplemented stub.)* |
| **Layer 4 (Orchestration)** | `app/scheduler/`, `app/channels/` | 4-detector deadline extractor & pure-functional escalation state machine (`T-7d`/`T-3d`/`T-24h`/quiet hours), 24-tool MCP stdio server, Google Calendar client & time-blocking engine, WhatsApp adapter. |
| **Layer 5 (API & UI)** | `app/api/`, `frontend/` | FastAPI REST/webhook entrypoint and Next.js 15 + Tailwind CSS v4 + `shadcn/ui` Tri-Pane Study Workspace. |

---

## 2. 24-Tool Model Context Protocol (MCP) Stdio Server

`backend/app/channels/mcp/server.py` implements a zero-dependency **JSON-RPC 2.0 over stdio** server so external AI agents can invoke study operations deterministically without shell guesswork:

| Tool Group | Count | Capabilities Exposed |
| :--- | :---: | :--- |
| **Course & LMS Sync** | 4 | Trigger incremental Moodle sync, list enrolled courses, list downloaded course materials, query course exam/formula-sheet policies. |
| **Timetable & Briefings** | 4 | Query dynamic SPLAN/PDF timetable (exact dates, natural-language dates, lab subgroups, shift/cancellation badges), refresh timetable (`splan`/`csv`/`pdf`), generate time-aware daily briefing (`auto`/`morning`/`remaining`/`evening`/`all`), generate exam-prep summary. |
| **Deadlines & Tasks** | 2 | Query partitioned deadlines (`<48h` urgent, `<7d` upcoming, `8+d` milestones, plus negative lookahead for overdue/completed review) and update task status. |
| **Notes & Conversion** | 3 | Tokenized keyword search across local Markdown notes (`search_notes`), bounded section reader (`read_note_section`), and on-demand PDF-to-Markdown conversion with optional Vision LLM offload. |
| **Math, Testing & Memory** | 5 | Symbolic math verification (`verify_math`), verified exercise-sheet PDF generation (`solve_exercise_sheet`), closed-book practice test sessions (`test_session`), natural-language/set answer grading (`record_test_answer`), and EWMA mastery/confusion tracking (`student_memory`). |
| **Google Calendar & Planning** | 6 | Free/busy gap calculation, event create/update/delete (with cross-calendar 404/410 fallback), academic schedule sync, and deterministic daily study auto-planning. |

### Stdio Framing Resilience (`REL-01`)
Third-party PDF/OCR libraries occasionally print progress text to `stdout`, which corrupts JSON-RPC framing. `server.py` captures `_real_stdout = sys.stdout` at module import and wraps every `dispatch_tool()` call inside `contextlib.redirect_stdout(sys.stderr)`, guaranteeing that only valid newline-delimited JSON-RPC frames reach `_real_stdout`.

---

## 3. Math Ingestion, SymPy Verification & Typst Compilation

```mermaid
flowchart LR
    PDF["Course Exercise PDF\n(MS Word + MathType)"] --> EXT["PyMuPDF + MATHTYPE_PUA_MAP\n(U+F000..U+F0FF)"]
    PDF --> VIS["200 DPI / 1000px Render\n+ Vision LLM Transcriber"]
    EXT --> MD["Canonical Markdown Notes\n(180 Files)"]
    VIS --> MD
    MD --> AST["AST Whitelist Validator\n(SEC-02: safe_sympify)"]
    AST --> SYM["SymPy Symbolic Verifier\n(Domain Filter + Back-Sub)"]
    SYM --> PLT["Matplotlib Figures\n(Unconstrained Sampling)"]
    SYM --> TYP["Typst 0.15.0 (<50ms Primary)\n/ pdftex Secondary Compiler"]
    PLT --> TYP
    TYP --> OUT["Verified Solution PDF"]
```

- **Why Vision + PUA Mapping Is Required:** Engineering math PDFs authored in MS Word + MathType encode symbols in Private Use Area codepoints (`U+F000..U+F0FF`) and draw square roots, absolute-value bars, and fraction rules as PDF vector paths. Plain `pdftotext` turns `|x + 1| = |x - 1|` into `x + 1 = x - 1`. Combining `MATHTYPE_PUA_MAP` with high-resolution page renders and Vision transcription preserves 2D spatial math.
- **Symbolic Verification (`verifier.py`):** Candidate roots are symbolically back-substituted (`sp.simplify(lhs - rhs) == 0`) and checked against maximal domain constraints before compiling solutions, rejecting extraneous roots automatically.

---

## 4. Google Calendar OAuth 2.0 & Deterministic Time-Blocking

`backend/app/channels/gcal/` separates network I/O (`client.py`) from pure interval arithmetic (`timeblocking.py`):

1. **OAuth 2.0 Lifecycle:** `GoogleCalendarClient` authenticates via desktop OAuth flow, stores tokens with `0600` permissions, performs silent background refresh via `creds.refresh(Request())`, and manages a dedicated secondary academic calendar.
2. **Interval Inversion (`Europe/Berlin`):** `merge_intervals()` coalesces overlapping busy blocks (lectures, personal events, protected `12:30–13:30` lunch), and `invert_intervals()` subtracts them from the `08:00–22:00` waking window to emit classified free gaps (micro-break, focused study, deep work) for deterministic study-block scheduling.

---

## 5. Security Controls & Honest Gaps

- **`SEC-01` Path Traversal Guard:** All file-reading MCP handlers (`handlers_notes.py`, `handlers_timetable.py`) resolve paths and assert `Path.is_relative_to()` against whitelisted root directories before opening any file.
- **`SEC-02` AST Math Whitelist:** `safe_eval.py` parses input with `ast.parse(..., mode="eval")` and allows only numeric/algebraic AST nodes (`ALLOWED_AST_NODES`), explicitly rejecting dunders, attributes, imports, and callables such as `eval`, `exec`, `open`, `os`, and `subprocess`.
- **Credential Vault (`core/vault.py`):** Stores LMS credentials encrypted with `AES-256-GCM` (`Argon2id` key derivation) and redacts secrets in `structlog` output.
- **Explicitly Unimplemented / Planned:**
  - `backend/app/rag/` is a stub; `search_notes` performs tokenized keyword matching over `data/markdown_notes/*.md` rather than `sqlite-vec` dense retrieval.
  - `backend/app/scheduler/state_machine.py` is pure-functional and tested, but an in-process `APScheduler` background runner is not yet mounted in `app/api/main.py`.
