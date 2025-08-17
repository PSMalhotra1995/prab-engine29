
# PRAB Rules — August 2025 (Locked, v29)

Output order:
- Age + Sex first line (e.g., 68M). If sex unknown → 'Age <n>'.
- Presenting complaint + duration
- PMH
- MH (neurosurgically relevant only: anticoagulants/antiplatelets, antiepileptics, steroids, chemo/RT)
- SH (functional baseline)
- O/e
- Imaging summary (≤2 lines: key finding + key negatives)
(blank line)

Then either:
- **Missing Information Required** (ONLY if triggered by operative/infection/CES), OR
- **Triage Status – <icon>** and **Plan** (only when info complete).

Triggers:
- Operative considered → Pre-op bundle (FBC, Coag, U&E, G&S) ± DOAC last dose.
- Infection suspected → CRP/WCC/Temp ± cultures, wound status, source, immunosuppression.
- CES suspected → Post-void residual (bladder scan), saddle anaesthesia, anal tone, S2–S4 sensation.

Formatting:
- Enforce a blank line after Imaging summary.
- Keep plan neutral; no protocol names; no operative directives.
- Strip any model-added 'Missing Information' sections; engine decides.
