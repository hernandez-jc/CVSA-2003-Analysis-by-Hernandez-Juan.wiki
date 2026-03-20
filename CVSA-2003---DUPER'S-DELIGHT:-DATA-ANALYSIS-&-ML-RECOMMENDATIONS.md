---
© 2026 Juan C. Hernandez - All Rights Reserved
CVSA-2003 ML Portfolio by hernandez-jc
Commercial use prohibited without permission
---

1500-Row Dataset Key Findings (Production ML Ready)
![Duper's Delight Dashboard](https://raw.githubusercontent.com/hernandez-jc/CVSA-2003-Analysis-by-Hernandez-Juan/main/cvsa_2003_1500rows_dupers_delight.png)

# 1500-Row Dataset Findings (v2.0 – Production ML Ready Insights)

**Enhanced multimodal behavioral observations** from the full ~1500-row dataset (post-v1.0 additions: duping delight, expanded visual/linguistic cues).  

**Critical Scientific Transparency Upfront**  
- CVSA-inspired tremor suppression (reduced 8–12 Hz microtremors as stress/deception proxy) is **historical domain knowledge** — independent peer-reviewed studies (e.g., NIJ 2008 field test on drug-use deception: ~50% overall accuracy; Hollien & Harnsberger 2008: chance-level; DoD Polygraph Institute 1996 mock-theft: ~49–50%) show voice stress analysis alone performs at or near **chance** for deception detection.  
- No rigorous external validation supports high standalone accuracy (e.g., 90%+ tremor absence as predictive).  
- Duping delight (Ekman concept: pleasure/contempt leak from successful deception) has limited empirical prevalence data — often low/context-dependent; high specificity claims lack broad support.  
- **Real value**: **Multimodal cluster fusion** (converging signals across voice + nonverbal + psycholinguistic cues) for reduced false positives, plus reproducible pipelines — directly transferable to LLM red-teaming, hallucination/deceit annotation, bilingual HR/compliance datasets.

**Core Observations from 1500 Rows**  
- **Tremor Suppression Pattern** (CVSA-inspired)  
  - Deception cases: **90%** "None" tremor detected  
  - Truth cases: **20%** "None" tremor  
  - Negative correlation: **-0.45** (observed directional pattern, but not proven predictive per independent research)  

- **Lip Bites as Nonverbal Indicator**  
  - Deception: **85%** "Yes" lip bites vs Truth: **15%** "Yes"  
  - Observed single-feature contribution: strong toward deception classification  

- **Duping Delight Prevalence** (Ekman-inspired micro-leak)  
  - **25%** overall prevalence in dataset  
  - 94 duping events detected across ~375 deception cases  
  - High observed specificity (0% in truth cases in this sample) — context-specific insight  

- **Multimodal Fusion Performance**  
  - Composite Correlation Score R² = **0.75** vs ground truth (6 modalities fused)  
  - Outperforms individual features in this dataset  
  - Logistic regression baseline ready (production train/test/validation splits)  

**Actionable ML Insights (Dataset-Specific)**  
1. **Priority Feature: Duping Delight** — high observed specificity in sample; potential for isolation forest / temporal clustering exploration (zero false positives in this data)  
2. **Strong Nonverbal Signal: Lip Bites** — 85% deception rate observed; single-feature baseline outperforms voice-only in sample; threshold exploration (>20% rate) possible  
3. **CVSA-Inspired Signal: Tremor Absence** — 90% in deception observed; feature importance #2 after lip bites in this fusion  
4. **Stress Proxy: Blinks >20/min** — 78% sensitivity / 72% specificity observed; real-time marker candidate  

**Production ML Roadmap (Conceptual – Based on This Dataset)**  
- **Phase 1: Tree-Based Baseline** (e.g., XGBoost) — 80/20 split; feature importance; expected exploratory metrics from sample patterns  
- **Phase 2: Temporal Modeling** — LSTM/GRU on 90ms segments (~37.5 min coverage); sequence pattern detection  
- **Phase 3: Multimodal Expansion** — Integrate facial landmarks (e.g., MediaPipe for micro-expressions); voice + visual fusion exploration  

**Business / Practical Value**  
- Observed single-feature strengths (e.g., lip bites 85%) → fused baselines for annotation/red-teaming  
- R²=0.75 composite → solid exploratory fusion starting point  
- 1500-row reproducible dataset → production pipeline foundation  
- Privacy-safe synthetic extensions possible → enterprise-friendly  

**ML Engineer Skills Demonstrated** 🔧  
- Synthetic dataset engineering (~1500 rows)  
- Multimodal feature fusion (R²=0.75 observed)  
- Time-series preprocessing (90ms segments)  
- Publication-ready EDA (8 visualizations)  
- Production ML roadmap design (baselines to temporal/video)  

**Technical Specs**  
- Python | pandas | seaborn/matplotlib  
- Generated/analyzed: March 2026  
- Source: `generate_cvsa_data.py` (v2.0 extensions)  

This v2.0 directly supports modern AI: cluster-based multimodal data for ethical evaluation, red-teaming LLMs on deceit/hallucination, bilingual psycholinguistic annotation in regulated domains.

**Keywords:** multimodal deception dataset findings, CVSA tremor fusion R² 0.75, duping delight Ekman observation, psycholinguistic lip bite analysis, reproducible ML behavioral pipeline

Last updated: March 2026

Next Steps: Contact for custom dataset generation or multimodal deployment
Juan Hernandez - AI Data Specialist 
github.com/hernandez-jc/CVSA-2003-Analysis-by-Hernandez-Juan![alt](url)
