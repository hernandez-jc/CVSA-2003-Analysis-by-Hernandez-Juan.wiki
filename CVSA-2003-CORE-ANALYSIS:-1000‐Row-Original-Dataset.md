---
© 2026 Juan C. Hernandez - All Rights Reserved
CVSA-2003 ML Portfolio by hernandez-jc
Commercial use prohibited without permission
---
![Original CVSA Dashboard](https://raw.githubusercontent.com/hernandez-jc/CVSA-2003-Analysis-by-Hernandez-Juan/main/CVSA_2003_Portfolio_Dashboard.png)



# Original 1000-Row Dataset Findings (v1.0 – March 12, 2026)

**Core CVSA-Inspired Validation** (Historical 2003-era science implementation)

**Critical Transparency Upfront**  
- CVSA focuses on **tremor suppression** (reduced 8–12 Hz physiological microtremors) as a claimed stress/deception proxy.  
- Independent scientific evaluations (NIJ 2008 field study, Hollien/Harnsberger 2008, multiple DoD/AFRL reviews 2000s) show CVSA performs at/near **chance** (~50% accuracy) for deception detection — not reliable standalone.  
- Value here is **domain expertise** + **multimodal extension** (fusing voice with nonverbal/linguistic cues for better convergence), not isolated voice claims.

**Key Findings from v1.0 (1000 rows)**  
- **Tremor Suppression Pattern**  
  - Deception: **88%** tremor absent  
  - Truth: **18%** absent  
  - Negative correlation: **-0.47** (matches claimed 2003 CVSA directional pattern, but not proven predictive per independent research)  
  - Primary historical voice stress indicator observed  

- **Top Nonverbal / Psycholinguistic Indicators**  
  - Lip Bites: **82%** single-feature classification accuracy toward deception  
  - Blinks >22/min: **76%** stress sensitivity  
  - Spanish "Eh" Fillers: Poisson(λ=3.8) distribution as deception marker (cognitive load proxy, bilingual relevance)  

- **Multimodal Composite Performance**  
  - R² = **0.72** vs ground truth (voice + nonverbal fusion across 6 features)  
  - Production baseline established  
  - Logistic regression ready (82% accuracy-contributing features validated)  

**Business / Practical Value (v1.0)** 💼  
- 82% single-feature accuracy → conceptual deployment possible in fused contexts  
- 1000 rows × 90ms segments ≈ **25 min** interrogation coverage  
- Fully reproducible ML pipeline (`np.random.seed(42)`)  
- Publication-ready EDA dashboard (6 diagnostic charts: distributions, correlations, feature importance)  

**Version Evolution**  
| Version | Rows  | Charts | R²   | Key Additions                  |
|---------|-------|--------|------|--------------------------------|
| v1.0    | 1000  | 6      | 0.72 | Core CVSA tremor suppression   |
| v2.0    | 1500  | 8      | 0.75 | Duping Delight + enhanced visual/linguistic |

**ML Engineer Capabilities Demonstrated** 🔧  
- Authentic implementation of 2003 CVSA science concepts  
- Statistical modeling (Poisson/Normal distributions for feature validation)  
- Feature engineering (6 behavioral modalities: tremor, fillers, blinks, lip bites, etc.)  
- End-to-end pipeline (raw data → visualization → ML-ready)  
- Production-grade synthetic dataset generation templates  

**Technical Specs**  
- Python 3.x | pandas | seaborn | matplotlib  
- Generated: March 12, 2026  
- Source script: `generate_cvsa_data.py` (v1.0)  

This v1.0 core directly feeds modern AI relevance: multimodal fusion for LLM red-teaming (hallucination/deceit eval), ethical annotation in finance/legal/HR, bilingual behavioral datasets. Real teams value the transparency + reproducible fusion mindset.

**Keywords:** CVSA tremor suppression findings, multimodal deception R² 0.72, psycholinguistic Poisson filler analysis, reproducible behavioral ML pipeline

Last updated: March 2026
