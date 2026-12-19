<div align="center">

# Cognexa

### Turn textbooks, PDFs, and GATE papers into an adaptive engineering learning workspace.

[![GitHub Stars](https://img.shields.io/github/stars/vigneshsornapudi-cyber/cognexa1?style=for-the-badge&logo=github)](https://github.com/vigneshsornapudi-cyber/cognexa1/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/vigneshsornapudi-cyber/cognexa1?style=for-the-badge&logo=github)](https://github.com/vigneshsornapudi-cyber/cognexa1/issues)
[![Last Commit](https://img.shields.io/github/last-commit/vigneshsornapudi-cyber/cognexa1?style=for-the-badge&logo=git)](https://github.com/vigneshsornapudi-cyber/cognexa1/commits/main)
[![Release](https://img.shields.io/badge/Engineering_Release-2026--09--08-7c3aed?style=for-the-badge)](https://github.com/vigneshsornapudi-cyber/cognexa1/blob/main/COGNEXA_FINAL_ENGINEERING_RELEASE_2026-09-08.zip)

**Upload once. Learn from the source. Practice without leaving the evidence behind.**

[Explore the release](https://github.com/vigneshsornapudi-cyber/cognexa1/blob/main/COGNEXA_FINAL_ENGINEERING_RELEASE_2026-09-08.zip) · [Report a bug](https://github.com/vigneshsornapudi-cyber/cognexa1/issues/new) · [Request a feature](https://github.com/vigneshsornapudi-cyber/cognexa1/issues/new)

</div>

---

## Why Cognexa?

Cognexa is a source-oriented AI learning platform for engineering students and technical professionals. Instead of asking a model to answer questions from memory, Cognexa extracts, retrieves, and structures knowledge from the documents you actually upload.

It combines:

- Document-grounded learning
- Adaptive practice
- Circuit and signal labs
- Visual source evidence
- GATE exam simulation
- Local or provider-based AI
- A deterministic fallback that remains usable without an AI provider

> Built for documents where diagrams, equations, layouts, and original visual evidence matter.

---

## Highlights

| | Capability | What it enables |
|---|---|---|
| 📄 | **Document intelligence** | Upload PDFs and learn from canonical source chunks, preserved page evidence, OCR, and grounded retrieval |
| 🧠 | **Adaptive learning loop** | Build a learner profile and receive coverage-aware practice based on detected strengths and gaps |
| ⚡ | **Bounded AI execution** | Process long PDFs in 10-page canonical chunks while keeping extraction and question-generation calls predictable |
| 🔌 | **Circuit workbench** | Drag components, wire terminals, inspect state, and connect diagrams to source-based explanations |
| 📐 | **ECE visual tools** | Explore representations, signals, formulas, schematics, tables, and learning explanations |
| 🎓 | **GATE exam simulator** | Work through extracted GATE questions with answer-key scoring and original question-region visuals |
| 🔒 | **Local-first AI gateway** | Use LM Studio or Ollama; provider keys stay in the browser and documents do not need to leave the machine |
| 🧪 | **Offline/deterministic mode** | Continue through the knowledge layer and existing profile even when no provider is available |

---

## A Learning Experience, Not a Chat Window

```mermaid
flowchart LR
    A[PDF / ECE document] --> B[OCR + layout extraction]
    B --> C[Canonical 10-page chunks]
    C --> D[Source-grounded RAG]
    D --> E[Adaptive tutor]
    D --> F[Assessment generator]
    D --> G[Circuit and visual labs]
    E --> H[Learner profile]
    F --> H
    G --> H
    H --> I[Targeted next-step practice]
```

The architecture separates local document processing, retrieval, provider routing, and learning state:

- **Extraction** converts documents into source-linked knowledge.
- **Retrieval** favors complete coverage across canonical document chunks.
- **Routing** selects an enabled AI provider and model.
- **Grounding** keeps questions and answers tied to uploaded source material.
- **Adaptation** tracks progress and determines the next learning target.

---

## GATE Source Engine

The GATE path is isolated from Cognexa's general document pipeline. It:

1. Reads PDF geometry with PDF.js.
2. Detects native question-header pages.
3. Segments questions from header to header.
4. Uses local raster OCR as needed.
5. Recovers MCQ/MSQ options and embedded answer-key rows.
6. Preserves original question-page visuals for CBT-style practice.
7. Scores against the answer key instead of inventing replacement questions.

The included engineering release reports a real EC2-2017 benchmark:

| Metric | Result |
|---|---:|
| PDF pages | 32 |
| Question pages | 29 |
| Unique questions recovered | 65 |
| Missing question numbers | 0 |
| OCR benchmark | 19.64 seconds |
| Answer-key pages | 31–32 |

The browser benchmark can vary by hardware. Treat the values as verification evidence, not a production SLA.

---

## Quick Start

The repository includes the complete engineering release as a ZIP archive.

### 1. Download or clone

```bash
git clone https://github.com/vigneshsornapudi-cyber/cognexa1.git
cd cognexa1
```

Unzip `COGNEXA_FINAL_ENGINEERING_RELEASE_2026-09-08.zip`, then enter the extracted release directory:

```bash
unzip COGNEXA_FINAL_ENGINEERING_RELEASE_2026-09-08.zip
cd COGNEXA_FINAL_RELEASE_2026-09-08
```

### 2. Install and run

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite.

### 3. Connect a local AI provider

For a private, local setup:

1. Install [LM Studio](https://lmstudio.ai/) or [Ollama](https://ollama.com/).
2. Start an OpenAI-compatible local server.
3. Enable CORS for LM Studio.
4. Open **Settings → AI Gateway**.
5. Use `http://localhost:8000/v1` for LM Studio or `http://localhost:11434/v1` for Ollama.
6. Select the loaded model and press **Verify API call**.

Load a vision-language model for PDF page vision, circuit extraction, and image-based capabilities.

---

## Available Commands

Run these from the extracted release directory.

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run regression` | Run the full Cognexa AI, extraction, transport, GATE, and adaptive regression suite |
| `npm run architecture-audit` | Audit architecture and execution contracts |
| `npm run simulation-test` | Run subject, circuit, and digital-simulation tests |

Windows dependency recovery scripts are included in the release:

- `scripts/repair-deps.cmd`
- `scripts/repair-deps.ps1`

---

## What Is Included

```text
COGNEXA_FINAL_RELEASE_2026-09-08/
├── src/
│   ├── engine/     # Extraction, retrieval, tutor, OCR, circuits, GATE, session state
│   └── ui/         # Practice, chat, labs, simulator, settings, visual presenters
├── datasets/       # GATE benchmark fixture and dataset notes
├── docs/           # Architecture and release documentation
├── reports/        # Benchmark outputs and evidence
├── release/        # Build reports, regression logs, and release verification
├── scripts/        # Dependency repair utilities
└── tests/          # Regression and simulation suites
```

---

## Engineering Status

The release reports code-side verification for:

- `npm run regression`
- `npm run architecture-audit`
- `npm run simulation-test`
- Real GATE PDF structural extraction
- Progressive document finalization
- Canonical 10-page batching
- LM Studio-compatible response normalization

Finalized reports and exact limitations are stored in the `release/` directory inside the archive.

> A physical LM Studio server or a clean dependency installation is required to certify those environment-dependent checks locally.

---

## Privacy and AI Providers

Cognexa supports local-first workflows:

- API keys are stored in browser state, not embedded in source.
- LM Studio and Ollama can run entirely on the local machine.
- Cloud providers can be added as optional OpenAI-compatible adapters.
- The core application remains usable in deterministic local-only mode.

Do not upload confidential material to a third-party provider unless you are authorized to do so.

---

## Contributing

Contributions are welcome. Strong contributions should include:

1. A reproducible issue or focused feature proposal.
2. Regression coverage for engine behavior.
3. Source-grounding evidence for retrieval or question changes.
4. A short verification summary and commands run.

Open an issue before large architectural changes so the implementation can stay aligned with the source-oriented design.

---

## Roadmap

- Cleaner plug-and-play source release
- More engineering domains and structured representations
- Additional local document/OCR backends
- Shareable learning sessions
- Reusable benchmark fixtures
- More polished hosted demo and visual walkthrough

---

## FAQ

**Does Cognexa require a paid AI API?**

No. LM Studio or Ollama can provide an OpenAI-compatible local provider.

**Can Cognexa work offline?**

The deterministic learning and simulation surfaces can work without a provider. AI-generated responses require a reachable model.

**Does AI replace the source?**

No. Source documents and original visuals remain the evidence layer. The GATE engine also uses the real question crop and answer key rather than generated replacements.

**Which systems does it support?**

The release is built with React, TypeScript, Vite, PDF.js, Tesseract.js, Supabase, and an OpenAI-compatible provider gateway.

---

<div align="center">

**If this project makes engineering learning more visual and grounded, give it a ⭐**

Built for students, tutors, and engineers who want to learn from the source.

</div>