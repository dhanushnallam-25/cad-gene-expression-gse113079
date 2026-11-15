# CAD Gene Expression Analysis (GSE113079)

A reproducible exploratory analysis of public gene-expression data from GEO study GSE113079. The notebook compares CAD patient and healthy-control samples using probe-level statistics and six classical machine-learning classifiers.

> **Research use only.** This project is an exploratory analysis of one cross-sectional cohort. It is not a medical diagnostic tool and does not assess future disease risk, severity, progression, or prognosis.

## Study and dataset

- **GEO accession:** [GSE113079](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE113079)
- **Samples described in this notebook:** 93 CAD and 48 healthy-control samples (141 total)
- **Assay:** Agilent microarray of peripheral blood mononuclear cells (PBMCs)
- **Features:** platform probe IDs; the workflow does not map probes to verified gene symbols

## What the notebook does

1. Downloads the processed GEO Series Matrix from NCBI GEO.
2. Reads sample metadata and labels samples using the GEO sample titles.
3. Checks sample alignment and applies basic probe quality filters.
4. Compares probe-level expression with Welch's t-tests and Benjamini–Hochberg false-discovery adjustment.
5. Tunes and compares six classifiers: LASSO logistic regression, RBF support vector machine, Random Forest, K-nearest neighbors, Gaussian Naive Bayes, and Gradient Boosting.
6. Evaluates models with stratified cross-validation on the training set and one held-out test split; saves tables, plots, predictions, and fitted models.

## Run it in Google Colab

1. Upload `CAD_GSE113079.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Run the notebook from top to bottom. It installs its Python dependencies and downloads the public GEO matrix.
3. Review the generated files in `/content/cad_biomarker_project/results/`. Colab storage is temporary; download any results you want to keep.

The notebook uses Python packages including NumPy, pandas, SciPy, scikit-learn, statsmodels, matplotlib, seaborn, and joblib. The data download requires internet access.

## Interpretation and limitations

- Model metrics come from a single held-out subset of the same GEO cohort; they are not independent external validation.
- The probe-level association tests are exploratory and are not adjusted for clinical or technical covariates.
- Expression features are probe IDs, not confirmed gene identities. A probe-level difference does not establish causation or a diagnostic biomarker.
- The outcome is cross-sectional CAD-versus-healthy-control status. The data do not measure prognosis or disease progression.

## Repository contents

- `CAD_GSE113079.ipynb` — complete analysis workflow, code, and result-review cells.

## Citation

Please cite the original GSE113079 study and GEO record when using the data. See the [GEO record](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE113079) for study details and citation information.
