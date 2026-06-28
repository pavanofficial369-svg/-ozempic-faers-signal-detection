# Signal Detection in FDA FAERS Data: Pharmacovigilance Analysis of Ozempic (Semaglutide)

## 📋 Objective
This project demonstrates an end-to-end pharmacovigilance signal detection workflow using real-world adverse event data, applying the same disproportionality methodology (PRR) used in actual drug safety surveillance.

## 🔍 Data Source & Method
- Pulled real case-level adverse event data via the **openFDA API** (public interface to FDA's FAERS database)
- Filtered cases to those where **Ozempic was coded as the primary suspect drug** (not just incidentally mentioned)
- Built a ~13,000-record comparator dataset (general drug reports) as a statistical baseline
- Calculated **Proportional Reporting Ratio (PRR)** for every reported reaction term
- Applied the **Haldane-Anscombe correction** for zero-count cells — a standard convention in real PV signal detection

## 📊 Key Findings

### Top 15 Clinical Signals by PRR
![Top Clinical Signals](top15_clinical_signals.png)

Independently surfaced known, clinically-documented GLP-1 class risks:
- Pancreatitis (PRR 21.2)
- Diabetic Ketoacidosis
- Acute Kidney Injury
- Retinopathy

### Signal Type Breakdown
![Signal Type Breakdown](signal_type_breakdown.png)

The *statistically strongest* signals were actually **device/use-error related** (dispensing errors, titration errors) rather than biological — likely reflecting Ozempic's injectable-pen format generating more administration-related reports than the largely-oral comparator set.

### Case Severity Distribution
![Serious vs Non-Serious](serious_breakdown.png)

## ⚠️ Methodological Limitations
- Comparator group is a random general sample, not a disease/class-matched comparator (real PV studies use matched controls)
- Use-error vs. adverse-reaction classification is a first-pass keyword heuristic — real case triage requires manual medical review and MedDRA System Organ Class coding
- PRR identifies statistical disproportionality, not causation — findings warrant clinical investigation, not direct causal conclusions

## 🛠️ Tools Used
Python (pandas, requests, matplotlib, seaborn) | openFDA API | MedDRA terminology | PRR methodology

## 📁 Repository Contents
- `ozempic_analysis.ipynb` — full notebook with code, data pulls, and PRR calculations
- `ozempic_all_signals.csv` — complete signal output (all reaction types)
- `ozempic_clinical_signals.csv` — filtered biological/clinical signals only
- `ozempic_raw_cases.csv` — raw case-level data used in analysis
- `top15_clinical_signals.png` — visualization of top signals by PRR
- `signal_type_breakdown.png` — use-error vs adverse-reaction proportion
- `serious_breakdown.png` — serious vs non-serious case distribution

## 👤 Author
Pavankumar — Healthcare professional transitioning into Clinical Data Science | PGD Clinical Research & Bioinformatics | [www.linkedin.com/in/pavankumarofficial369]
