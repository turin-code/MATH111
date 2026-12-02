# MATH 111 Curriculum Build — Progress & Resume Guide

**Last Updated:** 2026-12-02 22:24 (+06:00)  
**Status:** **COMPLETE (10 / 10 Deliverable PDFs Built & Verified)**  
**Target Spec:** `plan.md` (10 LaTeX-compiled PDFs for *Institute of Analytical Machines — MATH 111: Differential Calculus and Integral Calculus*, minimal headers/footers)

---

## 1. Overall Status Summary

| Stage | Status | Details |
|---|---|---|
| **1. Catalog & Audit All 83 Workspace PDFs** | **DONE** | All 15 BUET Term Final PDFs (+ 3 hidden MATH 143 IC papers in `Qpaper/ODE_Questions_Merged.pdf`), 14 DC slides, all DC/IC class notes, suggestion sheets, and textbook TOCs audited. |
| **2. Extract All BUET Term Finals (2010–2025)** | **DONE** | 118 raw DC sub-questions (13 papers) and 85 raw IC sub-questions (11 papers) transcribed verbatim in LaTeX. Duplicates between `Qpaper/` and `Calculus I/` (2021–22, 2022–23) verified identical and deduplicated. |
| **3. Master 7-Day Curricula & Problem Banks** | **DONE** | Canonical 7-day banks built with 0 omissions: **109 unique DC problems** (`1.1`–`7.10`) and **81 unique IC problems** (`1.1`–`7.11`). |
| **4. Shared LaTeX Style System** | **DONE** | `latex/iam_notes.sty` (color notes/solutions, minimal page-number footer) and `latex/iam_bw.sty` (strictly B&W condensed assignments/exams). |
| **5. Differential Calculus (3 PDFs)** | **DONE (3/3)** | All 3 PDFs authored, verified with `sympy`, and compiled cleanly (0 errors, 0 overfull `\hbox`es). |
| **6. Integral Calculus (3 PDFs)** | **DONE (3/3)** | All 3 PDFs (`IC_7Day_Notes.pdf`, `IC_7Day_Assignment.pdf`, `IC_7Day_Solutions.pdf`) authored, verified with `sympy`/`mpmath`, and compiled cleanly (0 errors, 0 overfull `\hbox`es). |
| **7. Comprehensive 3-Hour Exams (2 Sets = 4 PDFs)** | **DONE (4/4)** | Set I & Set II exam papers (strictly B&W, 2 pages each) and full color solution manuals (24 sub-parts each) authored, verified with `sympy`/`mpmath`, and compiled cleanly (0 errors, 0 overfull `\hbox`es). |
| **8. Final Visual & Math QA Pass** | **DONE** | All 10 LaTeX logs verified (`0` errors, `0` overfull `\hbox`es, `0` undefined references); representative pages rendered via `pdftoppm` and visually inspected. |

---

## 2. All 10 Completed Deliverables

| # | Deliverable PDF | Status | Pages | Verified Notes |
|---:|---|---|---:|---|
| 1 | `Readings/DC_7Day_Notes.pdf` | **DONE** | 55 | Days 1–7 complete (`latex/DC_Notes/day1.tex`–`day7.tex` + `DC_7Day_Notes.tex`). 0 errors, 0 overfull boxes. |
| 2 | `Assignment/DC_7Day_Assignment.pdf` | **DONE** | 7 | All 109 unique BUET DC problems (`1.1`–`7.10`), strictly B&W, condensed, no solution space, exact BUET citations. 0 errors, 0 overfull boxes. |
| 3 | `Assignment/DC_7Day_Solutions.pdf` | **DONE** | 95 | Full `sympy`-verified step-by-step solutions to all 109 problems (`latex/DC_Solutions/sol_day1.tex`–`sol_day7.tex` + `DC_7Day_Solutions.tex`) incl. `pgfplots`/`tikz` sketches. 0 errors, 0 overfull boxes. |
| 4 | `Readings/IC_7Day_Notes.pdf` | **DONE** | 57 | Days 1–7 complete (`latex/IC_Notes/day1.tex`–`day7.tex` + `IC_7Day_Notes.tex`), covering indefinite integration, Riemann sums, reduction/Wallis formulas, improper integrals/Beta-Gamma, curve tracing/area/arc length, revolution volumes/surfaces, and multiple integrals. 0 errors, 0 overfull boxes. |
| 5 | `Assignment/IC_7Day_Assignment.pdf` | **DONE** | 4 | All 81 unique BUET IC problems (`1.1`–`7.11`), strictly B&W, condensed, 2 double-sided sheets, exact BUET citations. 0 errors, 0 overfull boxes. |
| 6 | `Assignment/IC_7Day_Solutions.pdf` | **DONE** | 64 | Full `sympy`/`mpmath`-verified step-by-step solutions to all 81 problems (`latex/IC_Solutions/sol_day1.tex`–`sol_day7.tex` + `IC_7Day_Solutions.tex`) incl. TikZ sketches & exam-misprint notes. 0 errors, 0 overfull boxes. |
| 7 | `Exams/Comprehensive_Exam_1.pdf` | **DONE** | 2 | Set I 3-hour exam (`latex/Exams/Comprehensive_Exam_1.tex`, strictly B&W, 210 marks: Section A Q1–Q4 + Section B Q5–Q8, answer 3 from each). 0 errors, 0 overfull boxes. |
| 8 | `Exams/Comprehensive_Exam_1_Solutions.pdf` | **DONE** | 11 | Full color solutions to all 8 questions / 24 sub-parts of Set I (`latex/Exams/Comprehensive_Exam_1_Solutions.tex`), verified via `sympy`/`mpmath`. 0 errors, 0 overfull boxes. |
| 9 | `Exams/Comprehensive_Exam_2.pdf` | **DONE** | 2 | Set II 3-hour exam (`latex/Exams/Comprehensive_Exam_2.tex`, strictly B&W, 210 marks, zero overlap with Set I). 0 errors, 0 overfull boxes. |
| 10 | `Exams/Comprehensive_Exam_2_Solutions.pdf` | **DONE** | 12 | Full color solutions to all 8 questions / 24 sub-parts of Set II (`latex/Exams/Comprehensive_Exam_2_Solutions.tex`), verified via `sympy`/`mpmath`. 0 errors, 0 overfull boxes. |

---

## 3. Reference & Source Directories

- **Extracted Archives & Banks:** `latex/extracted/` (`DC_problem_bank.md`, `IC_problem_bank.md`, `slides_notes_audit.md`, `papers_*.md`)
- **Shared Styles:** `latex/iam_notes.sty`, `latex/iam_bw.sty`
- **LaTeX Sources:** `latex/DC_Notes/`, `latex/DC_Assignment/`, `latex/DC_Solutions/`, `latex/IC_Notes/`, `latex/IC_Assignment/`, `latex/IC_Solutions/`, `latex/Exams/`
- **Final PDFs:** `Readings/` (2), `Assignment/` (4), `Exams/` (4)
