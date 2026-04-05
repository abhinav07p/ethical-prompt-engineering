# Chapter 14: Ethical Prompt Engineering — Power, Bias, and Responsibility

## Bias Amplification in Agentic Prompt Pipelines

**Course:** INFO 7375 — Prompt Engineering for Generative AI | Northeastern University  
**Author:** Abhinav Kumar  
**Book:** *Design of Agentic Systems with Case Studies*  
**Chapter Type:** Type D — Governance and Risk Analysis

---

## Core Claim

> After reading this chapter, a student will understand how prompt-chain architecture in agentic pipelines amplifies demographic bias at each agent handoff well enough to design bias-attenuating interception layers without making the mistake of treating bias as a model-level problem solvable by better fine-tuning alone.

## Book's Master Argument

**Architecture is the leverage point, not the model.**

---

## Deliverables

| Deliverable | Link |
|---|---|
| **Substack Chapter** | [Chapter 14 on Substack](https://northeasternise.substack.com/p/chapter-14-ethical-prompt-engineering?r=6dsz5e&utm_campaign=post&utm_medium=web) |
| **Video (10 min)** | [YouTube — Explain → Show → Try](https://youtu.be/R1Akl-X8B0I) |
| **Jupyter Notebook** | `bias_amplification_demo.ipynb` |
| **Author's Note** | `authors_note.md` |

---

## Repository Structure

```
.
├── README.md                          # This file
├── bias_amplification_demo.ipynb      # Runnable notebook — 31 cells, 6 figures
├── authors_note.md                    # 3-page pedagogical report
```

---

## Notebook Overview

| Section | What It Does |
|---|---|
| **1. Dataset** | 20 synthetic resumes as matched pairs (Emily vs Lakisha) |
| **2. Agents** | 3-agent pipeline: Screener → Prioritizer → Recommender |
| **3. Undefended Pipeline** | Bias grows 4 pts → 10.6 pts — triggerable failure |
| **4. AI Scaffold** | AI proposes architecture + biased prompt, then HALTS |
| **5. Human Decision Node** | 2 AI claims rejected with architectural reasoning |
| **6. Defense Architecture** | DBPR + FAN + Circuit Breaker |
| **7. Comparison** | Defended (7.4 pts) vs Undefended (10.6 pts) |
| **8. Sensitivity Analysis** | Architecture matters even at 1% model bias |
| **9. Exercise** | 4 configs for reader to break the system |

---

## Key Results

| Pipeline | Final Gap | What It Proves |
|---|---|---|
| Undefended | 10.62 pts | Architecture amplifies bias |
| DBPR1 Removed | 9.29 pts | Single missing layer re-enables compounding |
| Fully Defended | 7.37 pts | Interception layers break the chain |
| All Defenses Off | 10.79 pts | Returns to undefended levels |

---

## Human Decision Node — AI Claims Rejected

**Rejection 1:** AI proposed DBPR alone as sufficient. Rejected — DBPR can't catch proxy bias. Corrected to DBPR + FAN + Circuit Breaker.

**Rejection 2:** AI proposed prompt including "consider name, university prestige, and geographic background." Rejected as direct bias vector. Corrected to score ONLY on experience, skills, education, and projects.

---

## Tools Used

| Tool | Contribution |
|---|---|
| **Bookie** | Wrote the chapter with Tetrahedron structure |
| **Eddy the Editor** | 3 priority fixes — epistemic disclosure, quantitative derivation, corrector-monitor pattern |
| **Figure Architect** | 10 high-assertion zones with figure prompts |
| **Courses** | 5 Bloom's Taxonomy learning outcomes |
| **Eddy the Storyboarder** | Scene-by-scene video script |

---

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/ethical-prompt-engineering.git
pip install pandas matplotlib seaborn numpy
jupyter notebook bias_amplification_demo.ipynb
```

---

*Architecture is the leverage point. The model is just what executes the architecture you designed.*
