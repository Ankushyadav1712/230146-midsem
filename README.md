# 230146-midsem

**Advanced Machine Learning — Mid-Semester Examination**
**Student:** Ankush (Roll No. 230146)
**Course:** 3rd Year, Semester 6 — NST, Rishihood University, Sonipat

---

## Selected Paper

**"Collaborative Filtering with Temporal Dynamics"**
- **Author:** Yehuda Koren
- **Venue:** KDD 2009 (ACM SIGKDD) — CORE A*
- **DOI:** [https://dl.acm.org/doi/10.1145/1557019.1557072](https://dl.acm.org/doi/10.1145/1557019.1557072)

The paper introduces time-varying user and item biases into matrix factorization models for rating prediction, capturing the temporal evolution of user preferences and item popularity.

---

## Repository Structure

```
230146-midsem/
├── README.md                 ← This file
├── llm_usage.json            ← Part A: LLM usage disclosure
│
└── partB/                    ← Part B: Reproduction & Analysis
    ├── requirements.txt      ← Python dependencies (CPU-only)
    ├── report.pdf            ← 4-page synthesis report
    ├── report.md             ← Report source (markdown)
    │
    ├── task_1_1.ipynb        ← Q1: Core contribution (markdown only)
    ├── task_1_2.ipynb        ← Q1: Key assumptions (markdown only)
    ├── task_1_3.ipynb        ← Q1: What the paper improves (markdown only)
    ├── task_2_1.ipynb        ← Q2: Dataset setup (MovieLens 100k)
    ├── task_2_2.ipynb        ← Q2: Model implementation (temporal CF)
    ├── task_2_3.ipynb        ← Q2: Results & reproducibility checklist
    ├── task_3_1.ipynb        ← Q3: Two-component ablation
    ├── task_3_2.ipynb        ← Q3: Failure mode analysis
    │
    ├── llm_task_1_1.json     ← LLM disclosure files (10 total)
    ├── ... 
    ├── llm_task_4_2.json
    │
    ├── data/                 ← Dataset files
    │   ├── README.md         ← Dataset source & usage
    │   └── ml-100k/          ← MovieLens 100k dataset
    │
    └── results/              ← All saved plots
        ├── rmse_convergence.png
        ├── predicted_vs_actual.png
        ├── error_distribution.png
        ├── ablation1_temporal_item_bias.png
        ├── ablation2_user_bias_drift.png
        ├── ablation_combined.png
        └── failure_mode.png
```

## Setup

```bash
cd partB
pip install -r requirements.txt
```

All notebooks are CPU-only and run top-to-bottom without errors. The MovieLens 100k dataset is included in `partB/data/`.