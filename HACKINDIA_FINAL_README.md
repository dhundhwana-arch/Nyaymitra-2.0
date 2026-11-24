# NYAYMITRA 2.0 — HackIndia Final Submission

**Project:** NYAYMITRA 2.0
**Developed by:** Divyesh Bambhaniya (Team DIVYESH INNOVATION)
**Hackathon:** HackIndia — AI for Lawyers Hackathon (PS-02: Access to Justice)
**Repository:** https://github.com/dhundhwana-arch/Nyaymitra-2.0 (main branch)

> Core Principle: NYAYMITRA 2.0 is a grounded legal-information and citizen-navigation platform — never legal advice and never a replacement for qualified lawyers or legal-aid authorities.

## 1. What Is Built & Verified Today (Prototype Achievements)
- Zero-CDN Citizen SPA (web/): 45 files, 1,636 JS lines, 6 citizen routes (#/home, #/assistant, #/complaint, #/library, #/departments, #/glossary) + privacy-isolated /admin console.
- Modular FastAPI Backend (backend/app/): 48 files (8,209 LOC), 10 routers exposing 41 API operations under /api/v1, 16 domain services.
- Embedded SQLite + FTS5 (data/nyaymitra.db): 22 tables, 30 indexes, 6 reversible SQL migration pairs (001-006), deterministic BM25 retrieval.
- Retrieve-or-Refuse AI Safety Core (backend/app/ai/guard.py): 5-500 char validation, prompt-injection defense, FTS5 retrieval capped at 4 rows, refusal on 0 matches, strict citation ID verification, guilt/outcome prediction filter, and provenance labeling (offline_grounded default).
- Privacy-by-Design Security (Self-Assessed): Strict CSP (no inline/eval), X-Frame-Options: DENY, textContent-only DOM, consent-gated complaints (confirmed: true), one-time SHA-256 owner tokens (generic 404 on wrong token), magic-byte upload validation (PDF/JPEG/PNG/WebP <= 10 MB), metadata-only admin views, redacted query logs, 180-day PII purge, and production startup preflight checks.
- Verified Automated Evidence: 475/475 passing tests (460 backend/tests + 15 tests), 92% backend coverage, 43/43 historical jsdom E2E checks, check_db.py RESULT: OK, pip-audit clean.
- Multilingual UI: 2 complete UI locales — English (en) and Gujarati (gu) with reload persistence; 21 additional locale catalogues scaffolded (5-10% machine-translated drafts).

## 2. Honest Current Prototype Boundaries
- 9 of 395 Constitution articles seeded; 0 official EN/GU Constitution PDFs ingested; 0 human-verified entries; 2,125 legacy Santali rows quarantined (non-served).
- External OpenAI-compatible LLM tested against local HTTP stub only; Web Speech API voice I/O, real-browser/mobile/screen-reader (NVDA/TalkBack), and load benchmarks pending.
- Synced Capacitor Android wrapper (android/) awaits JDK 17+ / Android SDK for APK build.
- Security controls are self-assessed only (no independent pentest or formal DPDP Act 2023 certification).

## 3. Future Roadmap (Next Additions After Prototype)
1. Stage B — Official Corpus & Legal Sign-Off: Ingest official English & Gujarati Constitution PDFs (scripts/import_constitution_data.py + diglot alignment) and complete qualified human legal verification via PATCH /api/v1/admin/articles/{id}/verification.
2. Real-Device, Voice & Multilingual Expansion: Complete human-reviewed translations for priority Indian languages beyond EN/GU; run real-browser, mobile, Web Speech API voice, and NVDA/TalkBack screen-reader QA.
3. Stage C — Production Hardening & Mobile Release: Benchmark live LLMs under citation/refusal guardrails, add per-user admin MFA, Redis rate limiting / PostgreSQL concurrency scaling, self-service DPDP deletion/export endpoints, signed Capacitor Android APK, and independent security audit.
4. Broader Legal-Aid Coverage: Expand verified references to BNS, BNSS, RTI Act, Consumer Protection Act, and verified NALSA/GSLSA/DLSA legal-aid directories.

## 4. Quick Local Run
    python3 -m venv .venv && source .venv/bin/activate
    pip install -r backend/requirements.txt
    cp .env.example .env
    python3 scripts/init_db.py --info && python3 scripts/check_db.py
    uvicorn backend.app.main:app --host 0.0.0.0 --port 8000

## 5. Key Submission Assets Included in This ZIP
- presentations/NYAYMITRA_2.0_HACKINDIA_FINAL_PRESENTATION.pptx (14-slide HackIndia pitch deck)
- reports/NYAYMITRA_2.0_TECHNICAL_REPORT.pdf (Technical Project Report)
- docs/user-guides/NYAYMITRA_2.0_USER_GUIDE.pdf (Citizen User Guide)
- docs/submission/NYAYMITRA_2.0_HACKINDIA_DEMO_SCRIPT.md (5-Minute Demo Script)
- docs/submission/NYAYMITRA_2.0_SETUP_DEPLOYMENT_GUIDE.md
- docs/architecture/NYAYMITRA_2.0_SYSTEM_ARCHITECTURE.md
- docs/testing/NYAYMITRA_2.0_TESTING_EVIDENCE.md
- docs/security/NYAYMITRA_2.0_SECURITY_PRIVACY_REPORT.md
- docs/submission/NYAYMITRA_2.0_LIMITATIONS_AND_ROADMAP.md
- docs/submission/NYAYMITRA_2.0_HACKINDIA_SUBMISSION_CHECKLIST.md
