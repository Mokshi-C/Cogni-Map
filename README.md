# CogniMap AI â€” Personalized, Credit-Aware Academic Pathway Recommendation System

> *"Your academic path, mapped around YOU."*

CogniMap AI is a full-stack, data-driven academic and career pathway recommender for CSE-allied undergraduate engineering branches (**CSE, AIML, AIDS, IT, Cyber Security, CSBS, and IoT & Embedded Systems**). It evaluates a student's completed coursework, grades, earned credits, prerequisite readiness, academic domain strengths, technical skills (with proficiency), subject interests, and career goals to produce **ranked, explainable pathway recommendations**.

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Solution Overview](#solution-overview)
3. [Key Features](#key-features)
4. [Tech Stack](#tech-stack)
5. [System Architecture](#system-architecture)
6. [Dataset & Schema](#dataset--schema)
7. [Feature Engineering & Scoring Formulas](#feature-engineering--scoring-formulas)
8. [Machine Learning Models & Hybrid Engine](#machine-learning-models--hybrid-engine)
9. [Model Evaluation & Accuracy](#model-evaluation--accuracy)
10. [API Reference](#api-reference)
11. [Frontend Routes & Components](#frontend-routes--components)
12. [Project Structure](#project-structure)
13. [Local Setup & Usage](#local-setup--usage)
14. [Testing & Reproducibility](#testing--reproducibility)
15. [Deployment Notes (Large Model File)](#deployment-notes-large-model-file)
16. [Known Limitations & Future Work](#known-limitations--future-work)

---

## Problem Statement

Undergraduate engineering students regularly make high-impact decisionsâ€”choosing specializations, electives, certifications, and career targetsâ€”without objective, data-driven guidance. Relying on peer trends, generic advice, or static course catalogs leads to three core issues:

1. **Pathway Misalignment:** Students pursue tracks that do not match their demonstrated academic strengths or completed coursework.
2. **Credit & Prerequisite Blindness:** Traditional advice rarely accounts for **cross-branch credit overlap** (e.g., an AIDS student who has already completed most Foundational and Core credits required for AIML) or prerequisite readiness for remaining courses.
3. **Opaque Recommendations:** Static guidance fails to connect course performance, skills, interests, and career goals into a transparent, auditable score.

---

## Solution Overview

CogniMap AI treats pathway recommendation as a **credit-aware, learning-to-rank regression problem** wrapped in a **transparent hybrid scoring layer**:

- Models each student against all **7 engineering branches** using `(student, candidate_branch)` pairs.
- Quantifies **credit overlap**, **prerequisite readiness**, **career-linked skill match**, **academic fit**, and **11 academic domain strengths** derived from a weighted `course â†’ skill â†’ domain` graph.
- Uses a trained **Random Forest Regressor** (built on top of a **Linear Regression** baseline) to predict a continuous compatibility score (0â€“100).
- Blends the ML base score with user-provided **career goals**, **interest subtopics**, **skill proficiency**, and a small **postgraduate (PG) preference tie-breaker**.
- Presents results through an interactive **React + Vite** web interface with charts, score breakdowns, domain strength bars, and pathway visuals.

---

## Key Features

- **Credit-Aware Cross-Branch Scoring:** Evaluates how many Foundational and Core credits earned in a student's current branch already count toward *other* target branches.
- **4-Step New Student Onboarding:** Guided flow (*Academic Profile â†’ Skills & Tech â†’ Interests & Subtopics â†’ Goals & Target*) with live backend SGPA/CGPA calculation.
- **Existing Student Discovery Dashboard:** Searchable database of 2,000 synthetic students with ranked Top-N pathway cards (1â€“7), bar chart, 4-factor radar chart, strongest-match breakdown, and 11 academic domain strengths.
- **11-Domain Academic Strength Profiler:** Credit-, skill-weight-, and domain-weight-normalized capability scores (0â€“100) calculated independently of raw GPA.
- **Interactive Visualizations:** Pathway flow diagram, clickable `TechStackConstellation`, and `LearningRoadmap` modules.
- **Explainable Scoring Breakdown:** Dedicated *Understand Your Score* page with expandable factor cards detailing what each metric measures, why it matters, and how to improve it.
- **Accessibility & Motion:** Supports `prefers-reduced-motion` via a custom hook and smooth GSAP route transitions with a sliding active navigation indicator.
- **Legacy Streamlit Interface:** Includes an earlier Streamlit UI (`app/app.py`) wired to the Linear Regression baseline.

---

## Tech Stack

### Backend & Machine Learning
| Technology | Version | Role |
|---|---|---|
| **Python** | 3.11 | Runtime language |
| **FastAPI** | `0.115.0` | REST API framework |
| **Uvicorn** (`[standard]`) | `0.30.6` | ASGI server |
| **scikit-learn** | `1.6.1` | ML modeling, splitting, CV, and metrics (**pinned for model deserialization**) |
| **pandas** | `2.2.2` | Tabular data processing & feature joins |
| **numpy** | `1.26.4` | Numerical computations & clipping |
| **joblib** | `1.4.2` | Model serialization/loading (`.joblib`, `.pkl`) |
| **matplotlib / seaborn** | `3.8.4` / `0.13.2` | EDA visualizations in notebooks |
| **Jupyter / nbformat / nbconvert** | `1.0.0` / `5.10.4` / `7.16.4` | Feature engineering & EDA notebooks |
| **Streamlit** | `1.36.0` | Legacy prototype UI (`app/app.py`) |

### Frontend (`web/`)
| Technology | Version | Role |
|---|---|---|
| **React** | `^19.2.8` | Component-based UI |
| **Vite** | `^8.2.0` | Dev server & production bundler |
| **React Router DOM** | `^7.18.2` | Client-side routing (4 pages) |
| **Recharts** | `^3.10.1` | Score bar chart & 4-factor radar chart |
| **GSAP** | `^3.15.0` | Route transitions & sliding navbar indicator |
| **oxlint** | `^1.75.0` | Frontend linting |

### Storage & Versioning
- **CSV Flat-File Store:** 8 linked relational CSV tables under `data/raw/` and 1 modeling table under `data/processed/`.
- **Git LFS:** Configured in `.gitattributes` to track the 167.81 MB `models/random_forest_pathway_model.joblib` artifact.

---

## System Architecture

### High-Level Flow

```mermaid
flowchart LR
    subgraph UI["Frontend (React + Vite :5173)"]
        A1["Home (/)"]
        A2["Existing Student"]
        A3["New Student (4-Step Wizard)"]
        A4["Understand Your Score"]
    end

    subgraph API["Backend API (FastAPI :8000)"]
        B1["GET /students, /courses, /skills, /branches"]
        B2["POST /academic-history/summary"]
        B3["GET /recommend/{student_id}"]
        B4["POST /recommend/new"]
    end

    subgraph Core["Scoring & ML Layer (src/)"]
        C1["academic_calculations.py<br/>SGPA / CGPA / Credits"]
        C2["domain_strength.py<br/>11 Academic Domains"]
        C3["personalized_scoring.py<br/>Hybrid Engine"]
        C4["RandomForestRegressor<br/>(models/*.joblib)"]
    end

    subgraph Data["Relational CSV Data (data/raw/)"]
        D1["8 Linked Tables<br/>2,000 students Â· 59 courses<br/>7 branches Â· 29 careers"]
    end

    UI --> API
    B2 --> C1
    B3 --> C3
    B4 --> C3
    C3 --> C2
    C3 --> C4
    C1 --> D1
    C2 --> D1
    C3 --> D1
```

### Hybrid Recommendation Pipeline

```text
Student Profile (Database Lookup OR New Student Form)
        â”‚
        â”œâ”€â”€â–º Completed Courses & Grades â”€â”€â–º Credit Completion % & Prerequisite Satisfaction %
        â”‚                               â”€â”€â–º Academic Fit (avg marks in target-branch required courses)
        â”‚                               â”€â”€â–º 11 Academic Domain Strengths â”€â”€â–º candidate_domain_strength_avg
        â”‚
        â”œâ”€â”€â–º Technical Skills â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º Skill Match % (overlap with branch career skills)
        â”‚                               â”€â”€â–º Skill Proficiency Match (Beginner 0.3 / Int 0.6 / Adv 1.0)
        â”‚
        â”œâ”€â”€â–º Interests & Subtopics â”€â”€â”€â”€â”€â”€â–º Interest Alignment (Low 0.2 / Med 0.6 / High 1.0)
        â”‚
        â”œâ”€â”€â–º Career Goals â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º Career Alignment (skill overlap with target careers)
        â”‚
        â””â”€â”€â–º PG Preference â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º Tie-breaker (+1.5 pts if branch aligns)
                        â”‚
                        â–¼
        RandomForestRegressor (5 features) â”€â”€â–º ml_base_score (0â€“100)
                        â”‚
                        â–¼
        Hybrid Blend: 0.70 Ã— ML + 0.10 Ã— Career + 0.10 Ã— Interest + 0.10 Ã— Proficiency + PG Bonus
                        â”‚
                        â–¼
        Ranked Pathways (7 branches) + Deterministic Explanation + Charts
```

---

## Dataset & Schema

All datasets live in `data/raw/` and are synthetically generated with **logically constructed, realistic relationships** (not randomly assigned) via `src/reference_data.py` and `src/generate.py`.

| Table | Rows | Columns | Purpose |
|---|---:|---:|---|
| `branches.csv` | 7 | 9 | Branch metadata, required/elective course IDs, credit thresholds, linked careers |
| `courses.csv` | 59 | 7 | Course catalog across Semesters 1â€“8 (`Foundational`, `Branch-Core`, `Elective`), credits (2â€“4), difficulty (1â€“5), prerequisite FK |
| `branch_course_requirements.csv` | 148 | 3 | Many-to-many junction linking branches to courses (`Foundational`, `Core`, `Elective`) â€” enables cross-branch credit overlap |
| `course_skill.csv` | 109 | 3 | Maps courses to **32 unique skills** with `skill_weight` (0.5â€“1.0) |
| `skill_domain_map.csv` | 48 | 3 | Maps the **32 skills** to **11 academic domains** with `domain_weight` summing to `1.0` per skill |
| `careers.csv` | 29 | 6 | Career roles, required skills, derived preferred courses, related branches, demand score (1â€“10) |
| `students.csv` | 2,000 | 18 | Synthetic students (Semesters 3â€“8; CGPA 2.0â€“9.0, mean 6.93), derived skills, noisy interests/goals |
| `student_course.csv` | 27,923 | 8 | Enrollment history (**27,659 Completed**, 264 Failed), marks, grades, credits earned, `semester_taken` |

**Processed Modeling Table (`data/processed/phase2_feature_table.csv`):**
- **14,000 rows Ã— 15 columns** (2,000 students Ã— 7 candidate branches).
- Target `pathway_compatibility_score`: range `24.8 â€“ 98.1`, mean `62.20`, std `10.79`.

### Supported Branches
| ID | Branch Name | Required Credits | Min Elective | Cohort Count |
|---|---|---:|---:|---:|
| `CSE` | Computer Science and Engineering | 65 | 6 | 465 |
| `AIML` | Artificial Intelligence and Machine Learning | 65 | 6 | 400 |
| `IT` | Information Technology | 65 | 6 | 323 |
| `AIDS` | Artificial Intelligence and Data Science | 68 | 6 | 280 |
| `CYSEC` | Cyber Security | 65 | 6 | 239 |
| `IOT` | IoT and Embedded Systems | 65 | 6 | 160 |
| `CSBS` | Computer Science and Business Systems | 67 | 6 | 133 |

### 11 Academic Domains (`skill_domain_map.csv`)
`AI / Machine Learning` Â· `Cloud / Distributed Systems` Â· `Computer Networks` Â· `Cybersecurity` Â· `Data Science` Â· `Database Systems` Â· `Mathematics` Â· `Operating Systems / Systems` Â· `Programming` Â· `Software Engineering` Â· `Statistics`

### Data Realism & Leakage Prevention
- **No future-semester leakage:** Enrollment records only include courses offered at or before `semester - 1`.
- **Latent aptitude is never stored:** Marks follow `aptitude + branch-relevance bonus (+6) âˆ’ difficulty penalty + noise (Ïƒ=8)`.
- **Realistic self-reporting noise:** Derived student skills use 80% recall plus a 15% chance of an unrelated bonus skill. Interests (75%), career interests (80%), and preferred specialization (85%) carry deliberate cross-branch noise.
- **Excluded from ML features:** `preferred_specialization`, `career_interest`, and `is_current_branch` are **never** fed into model training or prediction; they are retained only for held-out qualitative validation.

---

## Feature Engineering & Scoring Formulas

### 1. Official Grading Scale (`src/academic_calculations.py`)
| Grade | O | A+ | A | B+ | B | C+ | C | D+ | D | F |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Points** | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 0 |

$$\text{SGPA / CGPA} = \frac{\sum (\text{grade\_point} \times \text{credits\_earned})}{\sum \text{credits\_earned}}$$

### 2. Core Pathway Features (`src/pathway_scoring.py`, `src/recommend.py`)
- **Credit Completion %:** Earned credits from completed courses marked `Foundational` or `Core` for the target branch Ã· target branch `required_credits` Ã— 100.
- **Prerequisite Satisfaction %:** Prerequisites of *remaining* required courses already completed Ã· total prerequisites needed for remaining required courses Ã— 100 (`100.0` if none remain/needed).
- **Skill Match %:** `|student_skills âˆ© branch_career_required_skills| Ã· |branch_career_required_skills| Ã— 100`.
- **Academic Fit:** Mean marks in completed target-branch `Foundational`/`Core` courses (falls back to overall `avg_marks` for existing students, `0.0` for new students with no matching completed courses).
- **Candidate Domain Strength Avg** *(Random Forest feature)*: Mean domain strength across the domains mapped to the candidate branch in `BRANCH_TO_DOMAINS`.

### 3. Academic Domain Strength (`src/domain_strength.py`)
For each of the 11 domains, across completed courses:

$$w = \text{skill\_weight} \times \text{domain\_weight} \times \text{credits}$$

$$\text{Domain Strength} = \frac{\sum (\text{grade\_point} \times w)}{\sum (10 \times w)} \times 100$$

Returns `null` (`None`) for any domain with no completed courses touching it yet.

### 4. Ground-Truth Training Target (`pathway_compatibility_score`)
$$\text{Score} = 0.35 \times \text{Academic Fit} + 0.25 \times \text{Credit Completion\%} + 0.20 \times \text{Skill Match\%} + 0.20 \times \text{Prerequisite Satisfaction\%}$$

Rounded to 1 decimal place (range `0â€“100`).

### 5. Hybrid Personalization Formula (`src/personalized_scoring.py`)
Used by the live FastAPI recommendation endpoints:

$$\text{Final Score} = \text{clip}\Big(0.70 \cdot \text{ML}_{\text{base}} + 0.10 \cdot \text{Career} + 0.10 \cdot \text{Interest} + 0.10 \cdot \text{Proficiency} + \text{PG}_{\text{adj}},\; 0,\; 100\Big)$$

| Component | Weight / Bonus | Calculation & Fallback |
|---|---:|---|
| `ml_base_score` | **70%** | Clipped `RandomForestRegressor` prediction (0â€“100) |
| `career_alignment` | **10%** | Mean skill overlap ratio between selected career goals and target branch's required skills Ã— 100 (fallback: `ml_base_score`) |
| `interest_alignment` | **10%** | Level-weighted (`High: 1.0`, `Medium: 0.6`, `Low: 0.2`) match of selected subtopics against branch course names & skills, capped at 100 (fallback: `ml_base_score`) |
| `skill_proficiency_match` | **10%** | Proficiency-weighted (`Advanced: 1.0`, `Intermediate: 0.6`, `Beginner: 0.3`) overlap with target branch required skills Ã— 100 (fallback: `ml_base_score`) |
| `pg_adjustment` | **+1.5 pts** | Tie-breaker bonus when branch aligns with PG goal (`M.Tech`/`M.E.` â†’ CSE, AIML, IOT; `M.Sc.` â†’ AIDS, AIML, CSBS; `MS` â†’ CSE, AIML, CYSEC, IOT; `Undecided` â†’ 0.0) |

---

## Machine Learning Models & Hybrid Engine

Both trained models are **regressors** predicting the continuous `pathway_compatibility_score` (0â€“100) for each `(student, branch)` pair.

| Property | Baseline Model | Primary Model |
|---|---|---|
| **Artifact** | `models/linear_regression_baseline.pkl` | `models/random_forest_pathway_model.joblib` |
| **File Size** | 953 bytes | 175,960,561 bytes (~167.81 MB, Git LFS) |
| **Algorithm** | `LinearRegression` (scikit-learn) | `RandomForestRegressor` (scikit-learn) |
| **Feature Config** | `models/cognimap_features.json` | `models/random_forest_features.json` |
| **Input Features** | 4 (`academic_fit`, `skill_match_pct`, `credit_completion_pct`, `prerequisite_satisfaction_pct`) | 5 (same 4 + `candidate_domain_strength_avg`) |
| **Key Parameters** | Ordinary least squares (default) | `n_estimators=200`, `max_depth=None`, `min_samples_split=2`, `min_samples_leaf=1`, `max_features=1.0`, `random_state=42` |
| **Used By** | `src/recommend.py` & legacy `app/app.py` | `src/personalized_scoring.py` & FastAPI (`api/main.py`) |

### Learned Linear Regression Coefficients
| Feature | Coefficient |
|---|---:|
| `academic_fit` | `0.34999` |
| `credit_completion_pct` | `0.25001` |
| `prerequisite_satisfaction_pct` | `0.20003` |
| `skill_match_pct` | `0.19999` |
| *Intercept* | `-0.00099` |

### Random Forest Feature Importances (MDI)
| Feature | Importance |
|---|---:|
| `skill_match_pct` | **59.20%** |
| `prerequisite_satisfaction_pct` | **15.08%** |
| `academic_fit` | **14.42%** |
| `credit_completion_pct` | **10.90%** |
| `candidate_domain_strength_avg` | **0.40%** |

---

## Model Evaluation & Accuracy

Evaluated using a **student-grouped split** so no student ever appears in both train and test sets (preventing group leakage):
- **Split:** `GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)` grouped by `student_id`
- **Train set:** 11,200 rows (**1,600 students** Ã— 7 branches)
- **Test set:** 2,800 rows (**400 students** Ã— 7 branches)

### 1. Regression Performance (Saved Models)

| Metric | Linear Regression (Train) | Linear Regression (Test) | Random Forest (Train) | Random Forest (Test) |
|---|---:|---:|---:|---:|
| **RÂ² Score** | `0.999993` | **`0.999993`** | `0.999466` | **`0.996079`** |
| **RMSE** | `0.0292` | **`0.0290`** | `0.2491` | **`0.6786`** |
| **MAE** | `0.0253` | **`0.0252`** | `0.1363` | **`0.3700`** |
| **Within Â±1 pt** | â€” | `100.00%` | â€” | **`90.79%`** |
| **Within Â±2 pts** | â€” | `100.00%` | â€” | **`97.43%`** |
| **Max Error** | â€” | `0.0513` | â€” | `6.5185` |

### 2. 5-Fold GroupKFold Cross-Validation (Random Forest, `n_estimators=200`)

| Metric | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Mean (Â± Std) |
|---|---:|---:|---:|---:|---:|---:|
| **RÂ²** | `0.9949` | `0.9956` | `0.9967` | `0.9949` | `0.9959` | **`0.9956 Â± 0.0007`** |
| **RMSE** | `0.7988` | `0.7354` | `0.6251` | `0.7513` | `0.6594` | **`0.7140`** |
| **MAE** | `0.4114` | `0.3996` | `0.3631` | `0.4068` | `0.3672` | **`0.3896`** |

### 3. Ranking Accuracy (400 Held-Out Test Students)

| Ranking Benchmark | Linear Regression | Random Forest Regressor |
|---|---:|---:|
| **Top-1 vs. Ground-Truth Best Pathway** | `99.75%` | **`95.75%`** |
| **Top-3 vs. Ground-Truth Best Pathway** | `100.00%` | **`100.00%`** |
| **Exact 7-Branch Ranking Order** | `93.25%` | `63.25%` |
| **Top-1 vs. `preferred_specialization` *(held-out check)*** | `25.25%` | `24.75%` |
| **Top-3 vs. `preferred_specialization` *(held-out check)*** | `55.25%` | `54.25%` |
| **Top-1 vs. `current_branch` *(held-out check)*** | `28.50%` | `28.50%` |
| **Top-3 vs. `current_branch` *(held-out check)*** | `55.25%` | `53.75%` |

> **Important Note on Interpreting RÂ²:**
> The very high RÂ² (`0.996` RF / `0.999993` LR) reflects how accurately the models learn the project's **credit-aware composite scoring function** (`pathway_compatibility_score`, rounded to 1 decimal place). It should **not** be interpreted as classification accuracy on real-world graduation outcomes. Linear Regression achieves near-zero error (`0.029` RMSE) because the target is itself a linear combination of the 4 base features, whereas Random Forest (`0.68` RMSE) is used in the hybrid engine to capture non-linear feature interactions alongside `candidate_domain_strength_avg`. The ~25â€“29% Top-1 / ~54â€“55% Top-3 match against held-out `preferred_specialization` and `current_branch` reflects intentional cross-branch overlap, noisy student preferences, and early-semester students who have mainly taken shared foundational courses.

---

## API Reference

Base URL (local): `http://localhost:8000` (interactive docs at `/docs`). CORS is enabled for all origins (`*`).

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/students` | Returns all 2,000 students (`student_id`, `name`, `current_branch`, `semester`, `cgpa`) |
| `GET` | `/branches` | Returns the 7 branches (`branch_id`, `branch_name`) |
| `GET` | `/courses` | Returns the 59 courses (`course_id`, `course_name`, `credits`, `semester`) |
| `GET` | `/skills` | Returns sorted list of all 32 unique skills |
| `GET` | `/recommend/{student_id}?top_n=3` | Runs hybrid Random Forest scoring for an existing student; returns top `N` pathways |
| `POST` | `/academic-history/summary` | Computes `sgpa_by_semester`, `cgpa`, and `total_credits` from submitted `{semester_number, courses: [{course_id, grade}]}` |
| `POST` | `/recommend/new` | Runs hybrid Random Forest scoring for a new student profile |

### Example Request â€” `POST /recommend/new`
```json
{
  "completed_courses": [
    { "course_id": "C0001", "marks": 90 },
    { "course_id": "C0005", "marks": 88 },
    { "course_id": "C0022", "marks": 95 }
  ],
  "skills": ["Python", "Machine Learning", "Deep Learning"],
  "skill_proficiency": {
    "Python": "Advanced",
    "Machine Learning": "Intermediate",
    "Deep Learning": "Beginner"
  },
  "interests": {
    "AI / Machine Learning": {
      "level": "High",
      "subtopics": ["Deep Learning", "Computer Vision"]
    }
  },
  "career_goals": ["Machine Learning Engineer"],
  "pg_preference": "M.Tech",
  "top_n": 3
}
```

### Example Response Fields (per pathway)
`branch_id`, `branch_name`, `predicted_score`, `final_score`, `ml_base_score`, `career_alignment`, `interest_alignment`, `skill_proficiency_match`, `pg_adjustment`, `academic_fit`, `skill_match_pct`, `credit_completion_pct`, `prerequisite_satisfaction_pct`, `credits_earned`, `credits_required`, `explanation`, `domain_strengths` (all 11 domains).

---

## Frontend Routes & Components

| Route | Page | Description |
|---|---|---|
| `/` | `Home.jsx` | Animated hero canvas, project intro, 4 core factor cards, navigation CTAs |
| `/existing-student` | `ExistingStudent.jsx` | Student search, profile snapshot, Top-N slider, bar & radar charts, strongest match card, 11 domain strengths, pathway flowchart, `TechStackConstellation`, `LearningRoadmap`, expandable `PathwayCard` list |
| `/new-student` | `NewStudent.jsx` | 4-step wizard (*Academic Profile â†’ Skills & Tech â†’ Interests & Subtopics â†’ Goals & Target*) with live SGPA/CGPA summary and analysis overlay |
| `/understand-your-score` | `UnderstandScore.jsx` | Expandable explainer cards for the 4 base factors |

Environment variable (`web/.env.example`):
```env
VITE_API_BASE=http://localhost:8000
```

---

## Project Structure

```text
CogniMap/
â”œâ”€â”€ api/
â”‚   â””â”€â”€ main.py                         # FastAPI application & REST endpoints
â”œâ”€â”€ app/
â”‚   â”œâ”€â”€ app.py                          # Legacy Streamlit frontend (LR baseline)
â”‚   â”œâ”€â”€ style.css
â”‚   â””â”€â”€ assets/mascot.png
â”œâ”€â”€ data/
â”‚   â”œâ”€â”€ raw/                            # 8 linked relational CSV tables
â”‚   â”‚   â”œâ”€â”€ branches.csv
â”‚   â”‚   â”œâ”€â”€ branch_course_requirements.csv
â”‚   â”‚   â”œâ”€â”€ careers.csv
â”‚   â”‚   â”œâ”€â”€ courses.csv
â”‚   â”‚   â”œâ”€â”€ course_skill.csv
â”‚   â”‚   â”œâ”€â”€ skill_domain_map.csv
â”‚   â”‚   â”œâ”€â”€ students.csv
â”‚   â”‚   â””â”€â”€ student_course.csv
â”‚   â”œâ”€â”€ processed/
â”‚   â”‚   â””â”€â”€ phase2_feature_table.csv    # 14,000 (student, branch) modeling rows
â”‚   â””â”€â”€ backups/
â”‚       â””â”€â”€ students_pre_grade_migration_backup.csv
â”œâ”€â”€ models/
â”‚   â”œâ”€â”€ linear_regression_baseline.pkl  # Baseline model (953 B)
â”‚   â”œâ”€â”€ cognimap_features.json          # 4 LR feature names
â”‚   â”œâ”€â”€ random_forest_pathway_model.joblib # Primary RF Regressor (167.81 MB, Git LFS)
â”‚   â””â”€â”€ random_forest_features.json     # 5 RF feature names
â”œâ”€â”€ notebooks/
â”‚   â””â”€â”€ Phase2_Feature_Engineering_EDA.ipynb
â”œâ”€â”€ report/
â”‚   â””â”€â”€ CogniMap_Dataset_Architecture.md
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ reference_data.py               # Curriculum, branch, skill & career definitions
â”‚   â”œâ”€â”€ generate.py                     # Reproduces data/raw/*.csv
â”‚   â”œâ”€â”€ pathway_scoring.py              # Credit-aware reference scoring formulas
â”‚   â”œâ”€â”€ academic_calculations.py        # SGPA / CGPA / credit utilities (10-pt scale)
â”‚   â”œâ”€â”€ academic_history.py             # Academic history helper
â”‚   â”œâ”€â”€ domain_strength.py              # 11-domain weighted strength calculator
â”‚   â”œâ”€â”€ recommend.py                    # Linear Regression recommendation pipeline
â”‚   â””â”€â”€ personalized_scoring.py         # Hybrid Random Forest + personalization engine
â”œâ”€â”€ tests/
â”‚   â””â”€â”€ test_domain_strength.py         # Integrity & calculation tests for domain strengths
â”œâ”€â”€ web/                                # React + Vite frontend SPA
â”‚   â”œâ”€â”€ package.json
â”‚   â”œâ”€â”€ vite.config.js
â”‚   â”œâ”€â”€ .env.example
â”‚   â””â”€â”€ src/
â”‚       â”œâ”€â”€ App.jsx                     # Routes, loading screen, SVG network background
â”‚       â”œâ”€â”€ api.js                      # Backend API client
â”‚       â”œâ”€â”€ interestTaxonomy.js         # 11-domain â†’ subtopics taxonomy
â”‚       â”œâ”€â”€ style.css
â”‚       â”œâ”€â”€ hooks/usePrefersReducedMotion.js
â”‚       â”œâ”€â”€ components/                 # NavBar, RouteTransition, PathwayCard, ScoreCharts, etc.
â”‚       â””â”€â”€ pages/                      # Home, ExistingStudent, NewStudent, UnderstandScore
â”œâ”€â”€ .gitattributes                      # Git LFS rule for random_forest_pathway_model.joblib
â”œâ”€â”€ .gitignore
â”œâ”€â”€ requirements.txt                    # Pinned Python 3.11 dependencies
â””â”€â”€ README.md
```

---

## Local Setup & Usage

### Prerequisites
- **Python 3.11**
- **Node.js 18+** & **npm**
- **Git LFS** (if cloning from GitHub so the 167.81 MB Random Forest model downloads properly)

### 1. Clone & Install Backend
```bash
git lfs install
git clone https://github.com/Mokshi-C/Cogni-Map.git
cd Cogni-Map
git lfs pull

pip install -r requirements.txt
```

### 2. Start the FastAPI Backend
```bash
python -m uvicorn api.main:app --reload --port 8000
```
API docs are available at `http://localhost:8000/docs`.

### 3. Install & Start the React Frontend
In a second terminal:
```bash
cd web
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

To build the production frontend:
```bash
cd web
npm run build
```

### 4. Optional: Run the Legacy Streamlit App
```bash
streamlit run app/app.py
```

---

## Testing & Reproducibility

### Regenerate Synthetic Dataset
```bash
cd src
python generate.py
```

### Run Domain Strength Tests
```bash
PYTHONPATH=src pytest tests/test_domain_strength.py -v
```
*(Note: install `pytest` separately if not already installed in your environment.)*

### Quick Smoke Check of Recommendation Pipelines
```bash
python src/recommend.py
python src/academic_calculations.py
python src/domain_strength.py
```

---

## Deployment Notes (Large Model File)

`models/random_forest_pathway_model.joblib` is **167.81 MB**, exceeding GitHub's standard 100 MB per-file limit:
- It is tracked using **Git LFS** via `.gitattributes`:
  ```gitattributes
  models/random_forest_pathway_model.joblib filter=lfs diff=lfs merge=lfs -text
  ```
- On hosting platforms such as **Render** where the native Python runtime may not include `git-lfs` (and disables `apt-get`), host the `.joblib` binary as a **GitHub Release Asset** and download it with `curl -fsSL` into `models/random_forest_pathway_model.joblib` during the build command before `pip install -r requirements.txt`. Always verify the downloaded file is >100 MB and not an LFS pointer text file.
- Frontend deployment (e.g., **Vercel**) should set `VITE_API_BASE` to the deployed FastAPI service URL.

---

## Known Limitations & Future Work

- **Synthetic Training Data:** The dataset is carefully engineered for internal consistency and realistic noise, but real institutional student records should be used before production deployment.
- **UI/Documentation Drift:** The *Understand Your Score* page and legacy Streamlit app (`app/app.py`) still describe the earlier 4-feature Linear Regression model, while the live FastAPI backend serves the hybrid Random Forest pipeline.
- **Curated Frontend Roadmaps:** `TechStackConstellation` and `LearningRoadmap` currently use static frontend presets (`AIML`, `CYSEC`, and `default`) rather than backend-generated sequences, and the "BIGGEST OPPORTUNITY" callout in `ExistingStudent.jsx` is a static placeholder (`SQL & Machine Learning`).
- **Model Compression:** Compressing or pruning the Random Forest (e.g., tuning `max_depth`, `min_samples_leaf`, or using `compress=3` in `joblib.dump`) could shrink the 167.81 MB model artifact to avoid LFS/Release asset overhead while keeping near-identical accuracy.
- **Future Directions:** Real alumni outcome validation, SHAP-based local explanations, dynamic skill-gap roadmaps tied directly to `courses.csv` prerequisites, and personalized elective sequencing.

---

*Built with Python, FastAPI, scikit-learn, React, Vite, Recharts, and GSAP.*
