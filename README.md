# COX-2 inhibitor QSAR with machine learning

Machine-learning model to predict the potency (pIC50) of COX-2 inhibitors from molecular structure.

## Data
- Source: ChEMBL, target CHEMBL230 (human COX-2, Prostaglandin G/H synthase 2)
- File: `Cox-2_ChemBl.csv` (15,314 activity records, 49 columns)
- Downloaded: 21 December 2026

## Workflow
1. Data cleaning: IC50 values in nM, exact measurements only, converted to pIC50, duplicates merged
2. Molecular features: RDKit fingerprints and descriptors
3. Model: scikit-learn (random forest)
4. Evaluation: scaffold split, R², RMSE

## Tools
Python, pandas, RDKit, scikit-learn, Jupyter

## Status
In progress

## Data source
ChEMBL database (CC BY-SA 3.0).
