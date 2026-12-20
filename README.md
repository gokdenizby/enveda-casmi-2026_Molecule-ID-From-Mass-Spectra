# CASMI 26 Ranking & Reranking Notebook (V66AG / CUSTOM)

This repository/notebook is a Kaggle Jupyter notebook (`.ipynb`) configured with the **CUSTOM** variant and multi-stage reranking flags. It bundles runtime configuration, an embedded SHA-256-verified inherited source payload (`V66AG`), and diagnostic figures visualizing ranking gains.

> **Note (`casmi_rewrite`):** According to the description metadata, executable code cells are preserved byte-for-byte. The header note mentions a **0.526** score, while a later experimental reference cites a **0.527** checkpoint; the final scored run should be verified.

## Contents

1. **Runtime configuration:** Rollback switches (`V28_PARITY_ROLLBACK`, `V29_PARITY_ROLLBACK`), fusion weights (`VARIANT = 'CUSTOM'`, `w_top=0.25`, `w_mid=0.40`, `rescue=0`), time/session limits, and stage parameters.
2. **Inherited V66AG implementation:** Parent version code decoded via `base64.b85decode` + `lzma.decompress` to fit size limits, then executed (`exec`) after verifying its SHA-256 digest (`34a75f0b535dd0c81ee038ef9985c70ee61cf9d8fa6086764632ab8da1c98782`).
3. **Diagnostics and explanatory figures:** A `toy_fusion` simulation comparing reciprocal rank fusion (RRF) rules and a Tufte-styled (`#FFFFF8`) **Figure 1** visualization.

## Runtime & Environment Summary

| Parameter / Metric | Value | Context |
| :--- | :--- | :--- |
| Format | Jupyter Notebook (`nbformat 4.4`) | `__notebook__.ipynb` |
| Run mode | `smoke` (`COMMIT_MODE`) | Visible format sample |
| Variant | `CUSTOM` | `w_top=0.25`, `w_mid=0.40`, `rescue=0` |
| Accelerator | `nvidiaTeslaT4` | Output table notes Tesla T4 + Tesla T4 |
| Python | `3.13.16` | Pipeline notes it expects `3.12` |
| Output rows | `400` | Number of molecules in `sample_submission` |
| Papermill duration | ~2830.84 s | `2026-12-07T00:12:02Z` – `00:59:13Z` |

## Key Configuration Flags

* **Rollback flags:** `V28_PARITY_ROLLBACK` and `V29_PARITY_ROLLBACK` (when `False`, `NPX`, `NPF`, `E180X`, `FR325`, `APRIOR`, `UNIQ`, and `EXTLIB_TIER2_TAU` settings remain active).
* **Candidates & deduplication:** `OUTSIDERS_PER_MOLECULE = 20`, `ENABLE_K14_DEDUP = True`, `FRAG_ON_V2 = True`, `PHYSICAL = True`, `PROVENANCE = False`.
* **Network & library layers:** `ENABLE_N1C`, `ENABLE_N1C_DL1`, `ENABLE_P5_TAIL`, `RUN_FR325_AFTER_P5`, `ENABLE_FR325`, `ENABLE_APRIOR`, `ENABLE_UNIQ`, `ENABLE_NPX`, `ENABLE_NPF`, `ENABLE_E180X`.
* **Logging & time guard:** `TIME_GUARD_HOURS = 7.5`, `QUIET_LOGS = True` (detailed logs are written under `/kaggle/working/*.log`).

## Usage

1. Open the notebook in Jupyter or Kaggle.
2. Review the flags and budget/session limits (`*_BUDGET_S`, `*_SESSION_S`) in the **1. Runtime configuration** cell for your target hardware.
3. Ensure the **2. Inherited V66AG implementation** cell passes SHA-256 verification.
4. When the `SHOW` flag is enabled, the **3. Diagnostics and explanatory figures** cell generates the `toy_fusion` output and Figure 1.

## Limitations & Notes

* Notebook metadata shows `isGpuEnabled: false` and `isInternetEnabled: false`; full pipeline runs may require external data sources (competition and dataset versions listed in `dataSources`) and an appropriate GPU budget.
* Because the inherited V66AG block is carried as a compressed payload rather than an external `.py` module, storing the decompressed source alongside it is recommended for code review and diff tracking.
* Diagnostic figures (Figure 1) provide explanatory context on ranking shifts; they do not substitute for independent evidence of leaderboard improvement.
