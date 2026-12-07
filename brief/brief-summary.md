---
source: brief/P003_Medical Algorithm Development_Brief.docx (9 Nov 2026)
summary_by: agent, 2026-12-07 · status: needs review
---
# P003 brief — summary

**Why:** all algorithm code (MATLAB) sits on a workstation and disconnected devices with little control or versioning; a 510(k) device needs specified, controlled algorithms for V&V. All processing runs in the host software; the device only samples and applies settings.

**Success:** every calculation module specified and under formal GitHub control; Gate, Scan 1 and Scan 2 specified and ready for C# implementation and V&V.

**Parts:** 0 specs for all algorithms + code bases onto GitHub · 1 Gate · 2 Scan 1 · 3 Scan 2. Gen 1 (internal) global adjustment only; Gen 2 (submission) adds class adjustment, off-wrist and motion checks.

**Must-haves:** spec for all calculation modules; all relevant code bases under formal control (versioning, review, traceable releases); Gate/Scan 1/Scan 2 consistent with gating spec v0.7 with its open items resolved (Scan 2 output contract, parameter constraints, 8 s HR requirement, "optimal" vs "first adequate").

**Constraints:** departing algorithm developer leaves 25 Dec 2026, so code and knowledge are captured before then (P019); one-person workload, BD requests, lead also runs P020. Timeframe Q4 2026 – Q1 2027 (lead defines).

**Interfaces:** P002 Scan 1 table (lead sets capture time per setting) · P021 C# implementation from controlled specs · P006 V&V · P010 configuration management · P019 knowledge transfer · P001/P016 BD requests via the handler · P020 study-processing code into the controlled repository.

**References:** gating spec v0.7 draft + Executive Summary, Feasibility Review v0.4, SOP-003 (IEC 62304).

**Suggestions (lead to accept/reject):** inventory every code base early; prioritise Gate and Scan 1; lightweight branching/review/versioning convention for P010.

**Lead's first actions:** inventory + GitHub repos; agree part-handler roles with both handlers and the C# hand-over route with the host lead; deliverables + outline Gantt (max 5 tasks), kick-off, weekly report.

**Roles:** lead (NEERAJAN); handlers (technical, operations); team: departing developer, host lead, gating reviewer.
