# umemployement-data-analysis

Perfect ✅ — let’s zoom in on a pure Data Analytics project (no ML/AI complexity yet). We’ll keep it tight, step-by-step, exactly how an Analyst at a MAANG company would structure it.

⸻

🎯 Project Goal

Analyze how AI (Artificial Intelligence) advancements are affecting jobs in the U.S., comparing citizens vs immigrants, across sectors.

⸻

🔑 Steps (Analytics-Only Workflow)

1. Problem Definition
	•	Business Question: “Since the rise of Generative AI, how have employment, unemployment, and wages shifted across AI-exposed vs non-exposed occupations, and does this differ between U.S. citizens and immigrants?”
	•	Metrics: Employment levels, unemployment rates, and median weekly wages.

⸻

2. Data Sources
	•	CPS (Current Population Survey) → Monthly labor force, wages, occupation, nativity (citizen vs immigrant).
	•	SOC (Standard Occupational Classification) → Job codes to group occupations.
	•	AI Exposure Index → By occupation (OpenAI “GPTs are GPTs” or Brookings/Webb AI exposure study).

⸻

3. Data Preparation
	•	Collect CPS monthly files (2018–2025).
	•	Map OCC (CPS Occupation codes) → SOC 2018 codes.
	•	Merge with AI exposure index.
	•	Create groups:
	•	Citizen vs Immigrant (from CPS nativity flags).
	•	Low / Medium / High AI exposure (terciles).

⸻

4. Analysis Plan
	•	Descriptive Trends
	•	Line charts: Employment index (2019=100) → split by citizen vs immigrant × AI exposure group.
	•	Compare unemployment rates across groups.
	•	Track median weekly earnings over time.
	•	Before/After AI Diffusion
	•	Compare pre-2023 vs post-2023 averages for each group.
	•	Difference-in-Differences (DiD)
	•	High AI exposure vs low AI exposure, before vs after 2023.
	•	Interaction: Check if immigrants are affected differently than citizens.

⸻

5. Deliverables
	•	3 Core Charts:
	1.	Employment trend (citizens vs immigrants, by AI exposure).
	2.	Unemployment rate trend (same split).
	3.	Median wages trend (same split).
	•	One Table: Summary statistics (pre vs post 2023 changes by group).
	•	Executive Summary (1-pager): Key findings + implications.
