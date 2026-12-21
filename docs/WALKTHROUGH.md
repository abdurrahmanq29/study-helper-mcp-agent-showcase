# Study Helper MCP Agent — Engineering Walkthrough & Debugging Notes

This walkthrough follows the core user workflows across MCP, WhatsApp, and the Next.js 15 web workspace, documents real-world bugs encountered and fixed during development, and summarizes verified test evidence.

---

## 1. End-to-End Workflows

### Workflow A — Incremental Moodle 4.5 & StarPlan Synchronization
1. **Course Discovery:** Standard Moodle 4.5 `/my/courses.php` HTML renders empty skeleton cards because `block_myoverview` hydrates courses asynchronously via JavaScript. The sync engine queries `core_course_get_enrolled_courses_by_timeline_classification` via `/lib/ajax/service.php` (with a fallback to `<select id="calendar-course-filter">` on `/calendar/view.php`).
2. **Pre-Download Cache & Deduplication:** Because Apache `HEAD` responses on `pluginfile.php` omit `ETag` and `Content-Length`, `sync_engine.py` checks `(cmid, url_revision_int, Last-Modified, filename)` plus local disk existence before fetching, strips query strings (`?forcedownload=1`) to prevent corrupted filenames, and hashes downloaded streams with `SHA-256`.
3. **4-Detector Deadline Extraction:** Exam and exercise dates often live outside Moodle's Calendar API (inside `mod_label`, `.activity-description`, `mod_page` HTML bodies, or PDF headers). The extractor parses all four sources with bilingual (`de`/`en`) date handling and applies a **Current Semester Cutoff Gate** so recycled forum announcements from prior years are flagged `is_historical=True` and never trigger false alerts.
4. **Dynamic Timetable Sync:** `SplanClient` and `SplanParser` ingest `247+` semester sessions (CSV, iCal, weekly HTML) into SQLite `timetable_sessions`, tracking rotating lab subgroups (`Subgroup 1` vs `Subgroup 2`), shifted rooms (`SHIFTED`), extra sessions (`ADDITIONAL`), and cancellations (`CANCELLED`), with atomic local caching for offline use.

### Workflow B — Daily Briefing & Deterministic Calendar Time-Blocking
```mermaid
sequenceDiagram
    participant User as Student (Chat / MCP / Web)
    participant MCP as MCP Stdio Server
    participant DB as SQLite WAL (16 Tables)
    participant GCal as Google Calendar API

    User->>MCP: daily_briefing(mode="auto")
    MCP->>DB: Query today's timetable_sessions + urgent deadlines (<48h) + confusion_score > 0.2
    DB-->>MCP: Classes (with shift badges), urgent tasks, review debt, exam rules
    MCP-->>User: Structured daily pulse (Europe/Berlin)

    User->>MCP: gcal_auto_plan_day(date="tomorrow")
    MCP->>GCal: Fetch primary + academic calendar busy blocks
    MCP->>MCP: merge_intervals() + invert_intervals(08:00-22:00, lunch 12:30-13:30)
    MCP->>GCal: Create focused study blocks for top-priority deadlines
    GCal-->>User: Scheduled study events synced
```

### Workflow C — Closed-Book Math Practice & Tri-Pane Study UI
- **Closed-Book Practice Loop:** `test_session` serves verified exercise problems without spoilers; `record_test_answer` parses natural-language or algebraic derivations via `answer_parser.py` (supporting implicit multiplication and set notation without triggering `SEC-02` AST rejections), verifies exact set equality, and updates `student_concepts` EWMA mastery/confusion scores.
- **Tri-Pane Next.js 15 Workspace:** Displays the original course PDF (`react-pdf`), a Spoiler-Shield solution pane (progressively revealing intuition, steps, and final verified answer), and a contextual Tutor Chat pane backed by local Ollama Qwen or cloud LLM providers.
- **WhatsApp 3-Tier Math Rendering:** Adapts responses to mobile chat constraints: (1) inline Unicode symbols for short expressions, (2) server-rendered Retina `KaTeX` PNG cards for multi-line derivations, and (3) native Typst-compiled Solution PDF attachments.

---

## 2. Real-World Bugs Diagnosed & Fixed

| Bug / Failure Mode | Root Cause Found | Fix Applied |
| :--- | :--- | :--- |
| **MCP stdio JSON-RPC stream corruption** | Third-party OCR/PDF libraries wrote progress lines directly to `stdout`, breaking client JSON parsing. | Captured `_real_stdout = sys.stdout` at startup and wrapped every tool invocation in `contextlib.redirect_stdout(sys.stderr)`. |
| **Vector-drawn math symbols vanished in text extraction** | `pdftotext` dropped MS Word + MathType vector radicals (`sqrt`) and modulus bars (`|x|`). | Built `MATHTYPE_PUA_MAP` (`U+F000..U+F0FF`) + high-DPI Vision LLM transcription pipeline (`math_transcriber.py`). |
| **Flat horizontal plateaus on cubic function plots** | A prototype script clamped y-values symmetrically around zero, flattening local minima at `y ≈ -337.2` into straight lines. | Replaced clamped plotting with unconstrained Matplotlib sampling and true Cartesian axes intersecting at `(0, 0)`. |
| **Phantom MCP tool calls & schema mismatches** | Skill prompts referenced an outdated tool name and unused arguments (`problem_id`, `course_id`), causing tool-call errors. | Audited all 24 schemas (`schemas_study.py`, `schemas_solver.py`, `schemas_gcal.py`) for 1:1 handler parity and removed phantom tool references. |
| **Crashes on restricted Moodle activities** | Group- or date-locked items omitted `a.aalink`, causing `AttributeError`/`TypeError` during course parsing. | Guarded `a_tag = item.select_one("a.aalink")`, recording `is_restricted=True` and preserving `.availabilityinfo`. |
| **Missing `texlive-latex` (`article.cls`) on host Linux** | Host had `texlive-basic` (`pdftex`) without `article.cls` or `tcolorbox.sty`. | Standardized on embedded Rust `typst==0.15.0` Python wheel (`<50ms` compilation) as primary compiler with `/usr/bin/pdftex` (`amssym.tex`) fallback. |

---

## 3. Verification Evidence

- **Backend Unit, Security & Architecture Tests:** `168` test functions across `28` unit test files (`backend/tests/unit/`) covering Moodle HTML/AJAX snapshot parsing, StarPlan & natural-language date resolution, `SEC-01` path traversal, `SEC-02` AST math sandboxing, `REL-01` JSON-RPC framing, SymPy verification, Google Calendar CRUD/time-blocking, and Clean Architecture DAG / `<= 300`-line file ceilings.
- **Static Analysis:** `0` `ruff` errors across backend, scripts, and tests; `0` `mypy` strict errors across backend modules.
- **Frontend Verification:** `14/14` passing Vitest tests across `4` test files (`deadline-kanban`, `exam-countdown`, `spoiler-shield`, `styling-pipeline`), `0` TypeScript errors (`npm run typecheck`), and clean Next.js 15 production build (`next build`).

---

## 4. Known Limitations & Planned Work

1. **Keyword Search vs. Vector RAG:** `search_notes` currently performs tokenized keyword matching across `180` local Markdown files. Dense embedding retrieval (`sqlite-vec`) and Reciprocal Rank Fusion in `backend/app/rag/` remain planned.
2. **In-Process Reminder Daemon:** `backend/app/scheduler/state_machine.py` computes `T-7d` / `T-3d` / `T-24h` escalations and `22:00–07:00` quiet-hour suppression, but is not yet wired to an in-process `APScheduler` background loop inside FastAPI.
