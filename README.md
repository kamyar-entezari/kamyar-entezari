# Hi, I'm Kamyar Entezari
**Medical Student | ML/DL Pipelines for Protein Binder Screening & Biomedical Datasets**

I study medicine alongside machine learning and deep learning, focusing on building transparent, leakage-audited pipelines for protein binding prediction and biomedical data benchmarking.

---

### Shipped Publicly

**[protein-qsar-ml-pipeline](https://github.com/kamyar-entezari/protein-qsar-ml-pipeline)** (`v0.5.2`)  
A leakage-audited ML pipeline benchmarking EGFR binder prediction on the Adaptyv Bio competition dataset:
- Isolated sequence-homology, early-stopping, and tuning leakage (showing how AUROC dropped from an inflated **0.93** down to honest cluster-CV scores around **0.65**).
- Fixed length confounding in ESM log-likelihood features via `esm_pll_per_res` (Spearman correlation shifted from **-0.851** to **+0.121**, standalone AUROC **0.553 → 0.727**).
- Benchmarked regularized `LogisticRegression` against shallow GBDTs across **5×5 Repeated Cluster CV** (best AUROC **0.7736 ± 0.0760**), **username-grouped OOD** (**0.7504**), **leave-one-length-regime-out** (**0.731** mean), and a nanobody/VHH breakdown.

---

### Currently Exploring & Next Up
- **Generative Protein Design & Filtering:** Setting up reproducible `RFD4-Proteina` binder-generation workflows paired with cloud-based scoring and refolding pipelines.
- **Clinical & Biomedical ML:** Applying rigorous, leakage-free validation to tabular oncology and cardiology datasets.

---

### Stack
`Python` · `PyTorch` · `scikit-learn` · `CatBoost` · `LightGBM` · `XGBoost` · `pandas` · `NumPy` · `SciPy` · `Biopython` · `Matplotlib`

---

### Collaboration & Contact
Open to small-scope freelance projects (**leakage audits, dataset cleaning, baseline ML/DL benchmarking**) and research collaborations.

- **Email:** k.entezari22@gmail.com
- **LinkedIn:** [kamyar-entezari](https://www.linkedin.com/in/kamyar-entezari)
- **X:** [@Kamyar_Entezari](https://x.com/Kamyar_Entezari)
- **ORCID:** [0009-0008-0516-0376](https://orcid.org/0009-0008-0516-0376)
- **GitHub:** [@kamyar-entezari](https://github.com/kamyar-entezari)
