# P003 decisions

Append-only. Rows P003-D-001…010: **notes by NEERAJAN (compiled with ChatGPT), 2026-12-07; needs review** unless marked confirmed. Detail: updates/2026-12-07-context-export.md §5.

| ID | Date | Decision | Reason | Decided by (role) | Supersedes |
|---|---|---|---|---|---|
| P003-D-001 | 2026-11-10 | Runtime baseline is wrist-only (chest processing archived). Separate Short/Long Calibration repos only proposed (issue). | Deployable responsibilities | P003 lead · needs review | — |
| P003-D-002 | 2026-11-17 | FullCode is the core entry point; CSV reading lives in the example caller; example-only preprocessing removed | Align demo with runtime contract | P003 lead · needs review | — |
| P003-D-003 | 2026-11-23 | Release v1.0.0.1 with corrected SpO₂ coefficients and argument order; v1.0.0.1 remains app baseline (2 Dec) | Correct the SpO₂ calculation | P003 lead · needs review | — |
| P003-D-004 | 2026-11-25 | RR treated as unverified and outside verified outputs; Ck kept available; quality gating in the host. Partly uncertain: RR display status conflicts (issue). | RR needs reference validation; Ck may help the gate | P003 + P021 leads · needs review | — |
| P003-D-005 | 2026-12-02 | One SHA-256 checksum sidecar per release ZIP; record native build provenance (sidecar missing on v1.0.0.2: issue) | Verify imported bytes; tell rebuilds from new source | P003 + P021 leads · needs review | — |
| P003-D-006 | 2026-11-30 | Four-part release numbers; every changed build gets a new version (written rule pending: issue) | Traceability for hand-over and submission | P003 + P021 leads · needs review | — |
| P003-D-007 | 2026-11-30 | P002 gain/intensity combinations and capture time per setting agreed (decided in P002 meeting; input to P003 specs) | Prepare the lookup-table study | P002 meeting roles · needs review | — |
| P003-D-008 | 2026-12-02 | Caller supplies 128 Hz windows, owns per-recording state; first complete window counter = 1 (defaults and gap/reset rule open: issue) | Reproducible P021 interface | P003 + P021 leads · needs review | — |
| P003-D-009 | 2026-12-02 | Draft Scan 1/2 after reviewing P002 initial tests; finalise all three gating specs after the full P002 study | Table and criteria need study evidence | P003 lead · needs review | — |
| P003-D-010 | 2026-12-07 | The sample recording in the codebase examples is a test example, not clinical data | Stated by NEERAJAN | NEERAJAN | — |
| P003-D-011 | 2026-12-08 | The runtime build does not need the MATLAB Runtime; the generated C/C++ files run with only the Microsoft Visual C++ redistributable (tested with the host implementer) | Simpler host set-up than the MATLAB Runtime | P003 lead + P021 lead (meeting 2026-12-08) · needs review | — |
| P003-D-012 | 2026-12-08 | P002 runs in phases: an early batch (about 10–15 participants) is analysed with the agreed protocol before full collection, to check that the data needed for Scan 1/2 is captured; early data expected by end of January 2027 | Find capture problems early; supports P003-D-009 | P003 lead + P002 lead (meeting 2026-12-08) · needs review | — |
