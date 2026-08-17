KCN VERSION 9.1 — SINGLE-PAGE PENTACAM ZIP → NKPI

Upload ALL EIGHT files to the ROOT of the existing Streamlit GitHub repository.
Do not rename them and do not create a subfolder.

Root files:
1. kcn_dual_calculator_app.py
2. kcn_baseline_calibrated_model_bundle.joblib
3. kcn_two_scan_calibrated_model_bundle.joblib
4. requirements.txt
5. pentacam_component_index.html
6. pentacam_component_styles.css
7. pentacam_component_app.js
8. pentacam_component_bridge.js

The Python app creates its internal component folder automatically at runtime.

Streamlit settings:
- Main file: kcn_dual_calculator_app.py
- Python: 3.13

Workflow:
- Upload one Continuum ZIP for baseline or two ZIPs for longitudinal.
- The ZIP and images remain in the browser component.
- Review and confirm all values.
- Click Calculate NKPI now.
- Only the confirmed numeric payload is sent to Python.
- OD and OS scores appear below on the same page.

This is privacy-preserving by design but remains a research prototype requiring Northwestern privacy/security/IRB review before routine clinical use with PHI.
