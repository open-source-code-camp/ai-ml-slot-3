# ai-ml-slot-3

**Maintainer Proposal:** Divyanshu Prajapati (`@Divyanshu30P`)

## Proposed Project: PromptGuard — Open-Source LLM Safety & Prompt Injection Detector

**PromptGuard** is a lightweight, CPU-friendly Python toolkit designed to detect prompt injections, jailbreak attempts, and sensitive data leaks in LLM inputs and outputs—no GPU required.

### Problem It Solves
As students and indie developers integrate LLMs into web apps, most projects lack a simple, plug-and-play way to screen user prompts for malicious instructions or accidental PII leaks.

### Architecture & Tech Stack
- **Core:** Python, Regex/Heuristics, Scikit-learn (TF-IDF + Logistic Regression baseline)
- **API & Demo:** FastAPI + minimal HTML/JS playground
- **Testing & CI:** `pytest` + GitHub Actions for automated test runs

### Why It's Ideal for OSCC 2.0 Contributors
Every part of this repo breaks cleanly into beginner-friendly issues:
- **Good First Issues:** Adding labeled attack/benign prompt samples to `datasets/` (JSON/CSV), writing unit tests, improving docs.
- **Intermediate:** Building new heuristic detectors (e.g., base64 obfuscation, role-play jailbreaks, API key/email redaction).
- **Advanced:** Benchmarking lightweight classifiers and wrapping them into a FastAPI middleware.

### 3-Week Roadmap (Phase 2)
- **Week 1:** Core CLI scanner, initial prompt-injection dataset, and `pytest` suite.
- **Week 2:** FastAPI endpoint, PII redaction module, and contributor benchmarks.
- **Week 3:** Documentation, evaluation report, and interactive demo page.
