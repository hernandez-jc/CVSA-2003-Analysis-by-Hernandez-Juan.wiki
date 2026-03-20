# How This Multimodal Deception Cluster Dataset Was Engineered (2003–2008)

**Historical manual annotation process** — precursor to modern multimodal fusion pipelines for behavioral analysis, red-teaming LLMs, and high-stakes ethical evaluation (HR screening, compliance, credibility).

**Critical upfront transparency — no ambiguity or misrepresentation:**
- This dataset stems from **manual, human-driven work** ~2003–2008 using early 2000s audio recording tech + CVSA software.
- CVSA (Computer Voice Stress Analyzer) focused on **tremor suppression** (reduced 8–12 Hz physiological microtremors in voice) as a claimed proxy for stress/deception. Independent scientific studies (DoD, NIJ, peer-reviewed 2000s–present) show CVSA performs at or near **chance levels** (~50% accuracy or less) for deception detection — not reliable standalone.
- Value lies in **multimodal clustering**: combining voice + linguistic + visual cues for converging signals, not isolated unreliable metrics. This approach prefigures current AI fusion (audio/video/text) that achieves higher robustness (70–85%+ in benchmarks).
- Ground truth derived from **examiner/analyst feedback**, response contestation, source testimonies, or confessions — **not** automated or gold-standard validated like modern labeled datasets.

## Engineering Process Step-by-Step 🔍
1. **Raw Audio Collection & Listening (2003–2008 approx.)** 🎤  
   - Reviewed analog/digital interview/interrogation tapes (real high-stakes contexts).  
   - Manually transcribed spoken content for linguistic analysis.

2. **Initial Voice Stress Extraction (CVSA 2003-era tech)** 📈  
   - Ran segments through Computer Voice Stress Analyzer software.  
   - Focused on **tremor suppression** patterns: claimed reduction in laryngeal microtremors (8–12 Hz range) under stress/deception pressure.  
   - Output: graphical charts showing frequency modulations → binary/qualitative "suppressed" flags when stress indicators appeared.

3. **Cross-Validation with Screenshots & Notes** 📸  
   - Compared CVSA chart outputs side-by-side with audio timestamps.  
   - Noted alignment between tremor suppression signals and perceived deception contexts.

4. **Later Multimodal Annotations (post-initial CVSA)** 👀🗣️  
   - Manually counted co-occurring cues in the same time windows:  
     - `Eh_Fillers`: Spanish-specific "eh" hesitation fillers (cognitive load/hesitation marker, bilingual relevance).  
     - `Blinks_Per_Min`: blink rate spikes (anxiety/cognitive dissonance proxy).  
     - `Lip_Bites`: Yes/No binary (self-soothing/suppressed speech gesture).  
     - `Dupers_D` / Duping delight: Ekman-inspired micro-leak of pleasure/contempt from successful deception (subtle smirks/glee).  
   - These added as columns to timestamped rows.

5. **Ground Truth Assignment & Contestation** ✅  
   - Assigned `Ground_Truth` ("Deception" / "Truth") based on:  
     - Examiner/analyst contestation of responses.  
     - Cross-check with source testimonies, confessions, or external verification.  
   - Composite `Correlation_Score` calculated (0–1) fusing 6 modalities → higher scores when multiple cues converged on deception.

6. **Final Dataset Assembly** 🗃️  
   - ~1500 rows (timestamped segments).  
   - Columns: timestamp, Eh_Fillers, Blinks_Per_Min, Lip_Bites, Tremor_Hz (or "None"), Dupers_D (Ground_Truth), Tremor_Suppressed (1/0), Lip_Num, Duping_N, Correlation_Score.  
   - Sample CSV (150 of 1500 lines) in repo — full available on request.

## Why This Process Matters for Today's AI Teams (2025–2026) 🚀
- Demonstrates **human-expert annotation** for multimodal behavioral data — transferable to LLM red-teaming (hallucination/deceit eval), finance/legal compliance datasets, bilingual HR screening.  
- Shows reproducible fusion mindset: clusters > single cues (reduces false positives).  
- Bilingual (Spanish fillers) angle adds value for multilingual markets.  
- Privacy-safe synthetic extensions possible from this structure.

Files: sample CSV, analysis notebooks, feature code. Open to vetted collabs on fusion/red-teaming/annotation gigs.

**Keywords:** multimodal dataset engineering process, CVSA historical annotation, deception cluster fusion 2000s, psycholinguistic visual cues dataset creation, red-teaming behavioral data curation

Last updated: March 2026