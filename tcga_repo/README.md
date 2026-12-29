# TCGA Clinical Data Analysis — Exploratory Analysis and Survival Insights

Exploratory data analysis (EDA) of clinical data from The Cancer Genome Atlas (TCGA), a landmark cancer genomics program that has molecularly characterized over 20,000 primary cancer samples spanning 33 cancer types.

This project applies Python-based data analysis tools to extract patterns and insights from real-world clinical oncology data, covering patient demographics, diagnosis, treatment, and survival outcomes.

---

## Objectives

- Clean and preprocess raw, nested TCGA-GDC clinical data
- Explore patient demographics and diagnosis distributions (focusing on TCGA-BRCA)
- Perform rigorous survival analysis (Log-rank test, Kaplan-Meier, Cox Proportional Hazards)
- Quantify the independent clinical impact of age and stage on mortality
- Test whether gene expression improves survival prediction over age and stage (penalized Cox models, repeated cross-validation)
---

## Repository Structure

```
tcga-clinical-analysis/
├── notebooks/
│   ├── 01_data_cleaning.ipynb                      # Data loading, cleaning, preprocessing
│   ├── 02_exploratory_analysis.ipynb               # EDA: distributions, demographics, patterns
│   ├── 03_survival_insights.ipynb                  # Survival analysis and key findings
│   └── 04_transcriptomic_target_discovery.ipynb    # ML survival prediction from gene expression
├── data/
│   └── README.md                                   # Data source and download instructions
├── results/
│   └── plots/                                      # Output visualizations
├── requirements.txt                                # Python dependencies
├── .gitignore
└── README.md
```

---

## Dataset

**Clinical data source**: [GDC Data Portal — TCGA](https://portal.gdc.cancer.gov/)

TCGA clinical data includes:
- Patient demographics (age, gender, ethnicity)
- Diagnosis information (cancer type, stage, histology)
- Treatment data (surgery, radiation, chemotherapy)
- Survival outcomes (overall survival, days to death/last follow-up)

**Gene expression source**: [UCSC Xena — TCGA-BRCA HiSeq V2](https://xenabrowser.net/)
- 20,530 genes, log2-normalized RNA-seq counts
- 1,218 tumor samples
---

## Analysis Pipeline

### 1. Data Cleaning (`01_data_cleaning.ipynb`)
- Load raw clinical TSV files from GDC portal
- Handle missing values and inconsistent formatting
- Standardize column names and data types
- Export clean dataset for downstream analysis

### 2. Exploratory Analysis (`02_exploratory_analysis.ipynb`)
- Distribution of cancer types and subtypes
- Patient age and gender distributions
- Stage at diagnosis across cancer types
- Treatment patterns and frequencies
- Correlation analysis between clinical variables

### 3. Survival Insights (`03_survival_insights.ipynb`)
- Overall survival distributions by cancer type
- Kaplan-Meier survival curves
- Factors associated with survival outcomes (age, stage, treatment)
- Key clinical insights and findings summary

### 4. Gene Expression and Survival (`04_transcriptomic_survival.ipynb`)
- A cohort of primary tumors with one sample per patient and censoring
- Gene selection and penalized Cox models within each of the 25 splits
- Comparison—using the C-index between the clinical, gene-based, and combined models


---

## Dependencies

```bash
pip install -r requirements.txt
```

| Package | Purpose |
|---------|---------|
| pandas | Data manipulation and cleaning |
| numpy | Numerical computing |
| matplotlib | Static visualizations |
| seaborn | Statistical data visualization |
| lifelines | Survival analysis (Kaplan-Meier) |
| Repeated cross-validation splits|
| jupyter | Notebook environment |

---

## Usage

```bash
# Clone the repo
git clone https://github.com/Santi-20L/tcga-data-analysis.git
cd tcga-data-analysis

# Install dependencies
pip install -r requirements.txt

# Download data from GDC portal and UCSC Xena
# Place files in data/ folder (see data/README.md)

# Run notebooks in order
jupyter notebook notebooks/01_data_cleaning.ipynb
```

---

## Results

### Clinical Analysis (Notebooks 1–3)

**Cohort**: 1,036 TCGA-BRCA patients (1,025 female, 11 male), median age in the late 50s.

#### Stage and Diagnosis Distribution

![Stage and Diagnosis](results/plots/stage_diagnosis_distribution.png)

Most patients were diagnosed at Stage II, with Infiltrating duct carcinoma as the predominant histological subtype (~71% of cases) consistent with established breast cancer epidemiology.

#### Mortality by Stage

![Mortality by Stage](results/plots/mortality_by_stage.png)

Mortality increases with stage at diagnosis, from ~4-9% in early stages (IA-IIB) to ~78% in Stage IV. Stage IIIB showed a higher-than-expected mortality rate, likely due to its small sample size (n=23) rather than a genuine biological effect.

#### Survival Analysis: Early vs Advanced Stage

![Kaplan-Meier by Stage Group](results/plots/kaplan_meier_by_stage_group.png)

Kaplan-Meier curves show a clear separation in overall survival between early-stage (I-II, n=742) and advanced-stage (III-IV, n=235) patients. A log-rank test confirmed this difference is statistically significant (p = 3.53e-06).

#### Cox Proportional Hazards Model

![Cox Forest Plot](results/plots/cox_forest_plot.png)

A Cox model quantified the independent contribution of age and stage to mortality risk:

| Variable | Hazard Ratio | p-value | Interpretation |
|----------|-------------|---------|----------------|
| Age | 1.04 | < 0.005 | +4% risk per year of age |
| Advanced stage (III-IV) | 2.65 | < 0.005 | 2.65× higher risk vs early stage |

Concordance index: **0.74**. Stage at diagnosis emerged as a substantially stronger predictor of mortality than age, reinforcing the clinical value of early detection.

---

### Gene Expression and Survival (Notebook 4)

Does gene expression improve survival prediction over age and stage? The question is tested with penalized Cox models evaluated on repeated train/test splits.

**Revision note.** An earlier version of this notebook reported ROC-AUC 0.90 for a classifier of vital status. It was withdrawn after finding duplicated patient rows after merging the expression and phenotype files, an event defined from a column filled for only a minority of patients, and gene selection performed on all patients before the train/test split. This analysis replaces it.

**Cohort.** TCGA-BRCA data from UCSC Xena. The expression file has 1,218 samples from 1,097 patients; normal-tissue (114) and metastatic (7) samples were excluded, keeping one primary tumor per patient. Of these 1,097 patients, 1,080 have a usable outcome (151 deaths) and 1,058 also have known age and pathologic stage (142 deaths; 22 patients with unknown stage were excluded). Living patients are censored at their last follow-up. The median follow-up is about 2.4 years.

**Method.**
- 25 train/test splits (5-fold cross-validation repeated 5 times, stratified by event).
- Within each split, using the training patients only: the 500 most variable genes are kept and standardized, screened with univariate Cox models, and the 20 genes with the largest |z| are retained.
- Three ridge-penalized Cox models are fitted on the training patients and evaluated on the held-out patients with the concordance index (C-index): clinical (age and stage, with stage coded 1 to 4), genes only, and clinical plus genes.
- The number of candidate genes (500), the number of selected genes (20) and the penalties (0.1, 1, 10) were fixed in advance, nothing was chosen on test data, and all results are reported.

| Ridge penalty | Clinical | Genes only | Clinical + genes | Difference (mean, sd) | Splits where combined is better |
|---------------|----------|------------|------------------|-----------------------|----------------------------------|
| 0.1 | 0.750 | 0.632 | 0.727 | -0.023 (0.057) | 9 of 25 |
| 1 | 0.750 | 0.622 | 0.684 | -0.066 (0.067) | 7 of 25 |
| 10 | 0.749 | 0.615 | 0.666 | -0.084 (0.072) | 6 of 25 |

![C-index comparison](results/plots/survival_cindex_comparison.png)

**Result.** Age and stage give a C-index of about 0.75. Gene expression alone ranks patients better than chance (0.62 to 0.63 on average) but is unstable across splits (0.498 to 0.757 at penalty 0.1), and adding it to the clinical variables does not improve prediction: the combined model is on average lower, and a stronger penalty makes it worse instead of better. With about 114 deaths per training set and 20,000 candidate genes, this dataset does not support a reliable expression signature for overall survival beyond clinical stage.

**Limitations.**
- The training sets of the 25 splits overlap, so the standard deviations understate the real uncertainty.
- The ridge penalty also shrinks the age and stage coefficients; a variant with unpenalized clinical covariates was not tested.
- The proportional-hazards assumption was not tested.
- Follow-up is short for most patients, there is one dataset, and there is no external validation.
- The result does not exclude a biological signal, only that this pipeline did not detect a reliable one.

---

## Technical FAQs & Methodological Choices

**Q: Why did the earlier ROC-AUC of 0.90 disappear?**

A: It came from three errors: duplicated patient rows after the merge (normal and metastatic samples of the same patient), an event defined from a column filled for only 135 of 1,247 rows (patients without a date were labelled alive), and LASSO gene selection on all patients before the split. After fixing them, a model that uses genes alone reaches a C-index of about 0.63. The two numbers measure different things and are not comparable.

**Q: Why a survival model and not a classifier of vital status?**

A: "Alive" only means alive at the last contact, and follow-up lengths differ between patients. A Cox model evaluated with the C-index uses time and censoring, while a classifier of vital status ignores them.

**Q: What does the C-index mean?**

A: It is the probability that, for two comparable patients, the one with the higher predicted risk has the earlier event. A value of 0.5 is random ranking and 1.0 is perfect ranking. Age and stage alone reach about 0.75 here.

**Q: Why select genes inside each split?**

A: Selecting genes on all patients lets the selection see the outcomes of the test patients, which inflates the score. This was one of the errors of the earlier version. Now the gene screening is repeated in every training fold, and the test patients are used only for evaluation.

**Q: Why do the genes not improve on age and stage?**

A: This dataset cannot say. Plausible reasons are the small number of deaths per training set, strong clinical predictors, and selection noise among 20,000 candidate genes. A larger cohort or an external validation set would be needed to conclude more.

**Q: Did you tune the number of genes or the penalty?**

A: No. The 500 candidates, the 20 selected genes and the penalties were fixed in advance, nothing was chosen on test data, and all three penalties are reported. Stronger penalties did not help.

**Q: Why univariate screening plus a ridge Cox model, and not LASSO-Cox or random survival forests?**

A: The approach is simple, standard and keeps every step inside the training fold. With about 114 deaths per training set, more flexible models are unlikely to be supported by the data. LASSO-Cox and random survival forests were not tested and could behave differently.

**Q: You used log2-transformed data. Why not raw counts with DESeq2?**

A: DESeq2 is designed for differential expression between groups on count data. Here the genes enter survival models as continuous covariates, and the Xena matrix provides normalized log2 values. Genes were standardized with the statistics of each training fold.

**Q: Did you check for batch effects?**

A: No. The data come from the UCSC Xena TCGA-BRCA release (normalized values), no batch correction was applied and batch effects were not assessed. This is a limitation.

**Q: Why not nested cross-validation?**

A: Nested cross-validation is needed when hyperparameters are tuned on the data. Here the settings were fixed in advance and the gene screening is repeated inside every training fold, so the test patients are never used to make a choice.

**Q: Was the proportional-hazards assumption checked?**

A: No, and it is listed as a limitation.

## Author

**Santi Isgrò**
BSc in Computer Science — Università degli Studi di Catania,
MSc in Bioinformatics — in progress

---

## License

MIT License
