# TNK Inhalation Delivery System

> Emergency thrombolytic administration via nasal aerosol delivery — Lean Six Sigma Green Belt Certification Project

**Author:** Tejas Patel  
**Affiliation:** University of Illinois at Chicago — Biomedical Engineering  
**Duration:** October 2025 – April 2026  
**Methodology:** DMAIC | Statistical Process Control | Design of Experiments

---

## Overview

This project addresses critical inefficiencies in emergency thrombolytic administration for **acute ischemic stroke** patients. Current IV-based delivery requires skilled medical personnel, venipuncture, and complex weight-based dosing — resulting in treatment delays that exceed the critical therapeutic window.

The TNK (Tenecteplase) Inhalation Delivery System is a **nasal aerosol drug delivery device** that enables rapid administration by non-medical personnel, shifting the paradigm from hospital-dependent IV infusion to point-of-care deployment in public emergency scenarios.

## Key Performance Improvements

| Metric | Baseline | Improved | Change |
|---|---|---|---|
| Administration Time | 67.5 ± 22.5 min | 4.2 ± 0.8 min | **93.7% ↓** |
| Dosing Accuracy | 75% within ±10% | 94% within ±10% | **25.3% ↑** |
| Process Sigma Level | 2.8 | 4.6 | **64.3% ↑** |
| DPMO | 308,537 | 3,467 | **98.9% ↓** |

**Estimated Annual Economic Value:** $4.75M (ROI: 847%)

## Technical Specifications

| Component | Specification | Advantage |
|---|---|---|
| Nebulization | Piezoelectric vibrating mesh, 128 kHz, 1–5 µm MMAD | Optimal lung deposition, consistent particle size |
| Automated Dosing | Anthropometric weight estimation, 0.5 mg/kg | Eliminates manual calculation errors |
| Drug Formulation | Dual-chamber lyophilized TNK + saline with 32 mM sodium taurocholate | 9× bioavailability enhancement, 24-month stability |
| Safety System | Integrated BP/glucose monitoring, tamper-proof single-use | Prevents contraindicated administration |

## DMAIC Methodology

- **Define:** VOC analysis across patients, EMS, and healthcare facilities; SMART goals established
- **Measure:** Baseline data from 247 patients across 3 facilities; Gage R&R validated (<10% GRR)
- **Analyze:** Ishikawa root cause analysis (6M framework); hypothesis testing confirmed IV dependency and manual dosing as primary root causes
- **Improve:** 2³ factorial DOE for particle size optimization; pilot testing (n=25) achieved Cp=1.67, Cpk=1.52
- **Control:** SPC implementation with X-bar/R charts; control plan for particle size, drug stability, administration time, and dosing accuracy

## Optimized Process Flow

| Step | Activity | Time |
|---|---|---|
| 1. Safety Assessment | BP check (SBP <185, DBP <110); Glucose >80 mg/dL | 2.0 min |
| 2. Weight Calculation | Anthropometric measurement + automated dosing | 1.0 min |
| 3. Drug Administration | Chamber activation, mixing, nebulization via nasal mask | 1.2 min |
| **Total** | **3 steps — 100% value-added** | **4.2 ± 0.8 min** |

## Repository Contents

```
├── README.md
├── TNK_LSS.pdf    # Full Lean Six Sigma Green Belt project report
```

## Implementation Roadmap

| Phase | Timeline | Milestone |
|---|---|---|
| FDA Regulatory | Q2 2026 | 510(k) / IDE submission |
| Clinical Validation | Q3–Q4 2026 | Phase IIb efficacy studies (n=200) |
| Manufacturing | Q1 2027 | GMP facility, 10,000 units/month |
| Market Launch | Q2 2027 | Strategic EMS partnerships |

## License

This project was developed for academic purposes at UIC. Contact the author for collaboration or usage inquiries.
