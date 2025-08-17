
# PRAB Engine v29 — CUH Neurosurgery (Locked Rules)

**What’s in v29 (vs v28.1):**
- Same strict suppression of Missing Information unless **decision-changing triggers** (operative, infection, CES).
- **Age + Sex** enforced on the first line (e.g., `78F`; if sex unknown → `Age 78`).
- **Model-added 'Missing Information Required' blocks stripped** (engine controls this section exclusively).
- **Paragraphing guaranteed**: normalize `\n` and `
`; enforce blank line after Imaging summary.
- Optional **DEBUG switch** prints trigger decisions to console (see `prab/engine/llm.py`).

## Run
```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```
