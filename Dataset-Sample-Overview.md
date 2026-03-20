# Dataset Sample & Overview

**~1500 timestamped rows** (150-row excerpt in repo) of multimodal behavioral segments from 2003–2008 high-stakes recordings.

**Columns**  
- `wr` / timestamp (e.g., 0:00)  
- `Eh_Fillers` — count of Spanish "eh" fillers (cognitive load marker)  
- `Blinks_Per_Min` — blink rate (anxiety proxy)  
- `Lip_Bites` — Yes/No (self-soothing gesture)  
- `Tremor_Hz` — voice microtremor freq (CVSA-inspired; "None" if absent)  
- `Dupers_D` / Ground_Truth — "Deception" or "Truth" (validated via examiner feedback, testimonies, confessions)  
- `Tremor_Suppressed` — 1/0  
- `Lip_Num` — encoded lip bites  
- `Duping_N` — encoded duping delight (Ekman-inspired pleasure leak)  
- `Correlation_Score` — composite fusion score (0–1; higher with converging deception clusters)

**Sample Stats (from excerpt)**  
- Class split: ~63% Deception / ~37% Truth (imbalanced, realistic)  
- Mean Correlation: **0.78 Deception** vs **0.54 Truth** → strong separation on clusters  
- Overall mean score: ~0.69, range 0.3–1.0  

**Example Rows**  