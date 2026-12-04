# HW1: Descriptive statistics in cancer genomics

**Syune Shakaryan**

Three separate, executed Google Colab notebooks, organized by the problems and tasks in the final homework report. Analyses are descriptive only; no hypothesis tests are performed.

| Problem | Notebook | Open in Colab |
|---|---|---|
| 1. ERBB2 copy number and expression | [01_ERBB2.ipynb](notebooks/01_ERBB2.ipynb) | [Open](https://colab.research.google.com/github/syuneshakaryan/hw1-cancer-genomics-descriptive-statistics/blob/main/notebooks/01_ERBB2.ipynb) |
| 2. Colorectal tumor mutational burden | [02_TMB.ipynb](notebooks/02_TMB.ipynb) | [Open](https://colab.research.google.com/github/syuneshakaryan/hw1-cancer-genomics-descriptive-statistics/blob/main/notebooks/02_TMB.ipynb) |
| 3. Lung adenocarcinoma driver categories | [03_Lung_Drivers.ipynb](notebooks/03_Lung_Drivers.ipynb) | [Open](https://colab.research.google.com/github/syuneshakaryan/hw1-cancer-genomics-descriptive-statistics/blob/main/notebooks/03_Lung_Drivers.ipynb) |

## Viewing and running

Tables, interpretation answers, and graphs are saved inside the notebooks and can be viewed without running them. To rerun in Colab, upload your own copy of `Homework_1_Cancer_Genomics_Data.xlsx` with the Files panel, then run cells from top to bottom. In a local Jupyter session, put that workbook in the notebook's working directory and install the packages listed in `requirements.txt`.

## Dataset descriptions

- **ERBB2:** 71 METABRIC breast tumors; patient ID, SNP6-based Gain/Neutral status, and normalized expression. Actual workbook tab: `1_ERBB2`.
- **TMB:** 40 TCGA PanCancer Atlas primary colorectal tumors from a nonrandom teaching extract; sample ID and nonsynonymous mutations/Mb. Actual workbook tab: `2_TMB`. All 40 measurements are retained.
- **Lung drivers:** 733 tumors tested for 10 oncogenic drivers, recorded as one mutually exclusive category per row, including no-detected-driver and multiple-gene categories. Actual workbook tab: `3_Lung_drivers`.

**No dataset files are included.** Printed patient-level input tables are removed from saved outputs; aggregate results and the requested graphical results remain. The data-upload instructions do not download or publish a dataset.
