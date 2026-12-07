---
protocol: 0.3
project: P003
classification: confidential-ip
updated: 2026-12-07
source: brief 2026-11-09; NEERAJAN's notes (compiled with ChatGPT) 2026-12-07 — needs review
---
# P003 — Medical Algorithm Development
Goal: every calculation module specified and under formal GitHub control; Gate, Scan 1 and Scan 2
specified and ready for C# implementation and 510(k) V&V.
Product: C3 wrist-worn multi-wavelength pulse oximeter (OPM); host software runs all processing; engine
outputs pulse rate and SpO₂. Approved intended-use statement not yet referenced.
Deliverables:
- SPEC for all calculation modules, SWREQs, interface definitions, linked test cases and evidence
- All relevant code bases under formal control (versioning, review, traceable releases)
- Gate, Scan 1, Scan 2 specs consistent with gating spec v0.7, open items resolved
- Controlled hand-over to host implementation (P021)
Parts: 0 inventory, GitHub, specs · 1 Gate · 2 Scan 1 · 3 Scan 2. Timeframe Q4 2026 – Q1 2027 (lead defines).
Scope in: wrist runtime (FullCode), short/long calibration, Gate/Scan 1/Scan 2, release and hand-over,
design rationale, validation module.
Scope out (current baseline): chest processing (archived); RR as a verified output (status open);
non-128 Hz input; firmware changes.
Roles: lead NEERAJAN · technical and operations handlers · departing algorithm developer (knowledge, P019) ·
host software lead (P021) · P002 lead · gating reviewer (Scan 1 wording) · Engineering/Operations/QARA (SPEC approval)
Dependencies: P002 Scan 1 table · P021 C# implementation · P006 V&V · P010 configuration management ·
P019 knowledge transfer · P020 processing code into controlled repo · P001/P016 BD requests via handler
Constraints: developer departs 24 or 25 Dec 2026 (sources differ): capture first · capacity shared
with P020 · no clinical data in this repo · code stays in the codebase, read by lease only ·
algorithm detail is confidential IP
Key references: gating spec v0.7 + Executive Summary; Feasibility Review v0.4; SOP-003 (IEC 62304);
QF-005; FDA software guidance (context export §4.7)
Technical notes: updates/2026-12-07-context-export.md §4 (moves to technical/ in PR 2)
Skill notes: report: audience + IP check per report · toclarify: expert role = departing algorithm developer
