# COX-2 QSAR with Machine Learning

Ligand-based 2D-QSAR regression model that predicts the potency (pIC50) of compounds against human cyclooxygenase-2 (COX-2, ChEMBL target CHEMBL230). Built as a learning and portfolio project in cheminformatics and ML-based drug discovery.

## Objective
- Curate public COX-2 bioactivity data from ChEMBL.
- Train and validate an ML model that predicts pIC50 from molecular structure.
- Estimate how reliable the model is for compounds from new chemical families (applicability domain).

## Workflow
1. **Data**: 15,314 COX-2 activity records downloaded from ChEMBL (human target CHEMBL230).
2. **Curation**: kept IC50 values with exact relation (`=`) in nM, converted to pIC50 (9 - log10 IC50[nM]), merged repeated measurements per compound (median), giving 4,528 compounds.
3. **Cleaning**: removed 18 compounds with MW < 150 or > 900, kept the largest fragment of salts/mixtures, merged 1 duplicate structure. **Final dataset: 4,509 compounds** (`cox2_clean.csv`).
4. **Features**: Morgan fingerprints (radius 2, 2048 bits, RDKit).
5. **Models**: Random Forest, SVR, KNN (scikit-learn).
6. **Validation**: random split, scaffold split, scaffold-grouped 5-fold cross-validation, Y-randomisation, applicability-domain analysis (Tanimoto similarity).

## Results

### Random split (80/20), Random Forest
| R2 | RMSE | MAE |
|---|---|---|
| 0.618 | 0.721 | 0.537 |

### Scaffold split (Murcko scaffolds, 80/20), Random Forest
| R2 | RMSE | MAE |
|---|---|---|
| 0.184 | 1.107 | 0.843 |

### Scaffold-grouped 5-fold cross-validation
| Model | R2 | RMSE |
|---|---|---|
| Random Forest | 0.238 | 1.053 |
| SVR | 0.240 | 1.052 |
| KNN (k=5) | 0.181 | 1.092 |

### Y-randomisation (5 runs, shuffled pIC50)
Shuffled R2 = -0.174, -0.170, -0.092, -0.224, -0.181 (real model: 0.618). The model learns real structure-activity relationships and is not a chance result.

![Predicted vs experimental pIC50](pred_vs_exp.png)

## Key findings
- A random split is optimistic (R2 0.62). On new scaffold families the performance drops to R2 of about 0.2.
- Different algorithms give similar scores, so the limit is the information in 2D ligand-only features, not the algorithm.
- The compound-only scaffold-split performance (R2 about 0.2, RMSE about 1.05) is in line with the compound-only baseline reported for COX data by Cortes-Ciriano et al. (J Cheminform 2015; R2 = 0.17, RMSE = 1.09).
- Predictions should be used only for compounds inside the applicability domain.

## Applicability-domain case study
A natural-product flavanone was used as a query compound.
- Highest Tanimoto similarity to the training set: **0.33** (mean of the top 5: 0.30), which is outside the model's applicability domain.
- Only 7 flavanones and 0 flavones are present in the training data, all with measured pIC50 of about 4-5.
- Predicted COX-2 pIC50: about 4.8 (IC50 about 15 uM) with an estimated error of about +/-1 log unit. This is an indicative value only and says nothing about anticancer (cell-based) activity.

## Limitations
- IC50 values come from different assays and laboratories (experimental noise limits the achievable R2).
- 2D fingerprints ignore stereochemistry and 3D shape.
- No protein or binding-site information is used (ligand-based only).

## Files
- `Cox-2_Chembl.ipynb`: full analysis notebook
- `Cox-2_ChemBl.csv`: raw ChEMBL download
- `cox2_clean.csv`: curated dataset (4,509 compounds)
- `pred_vs_exp.png`: predicted vs experimental plot

## Tools
Python, pandas, NumPy, RDKit, scikit-learn, matplotlib, Jupyter.

## Data source
ChEMBL database, target CHEMBL230 (human COX-2).

## Next steps
- Add physicochemical descriptors to the fingerprints.
- Compare gradient boosting and graph neural networks (Chemprop).
- Extend the training set with additional flavonoid and natural-product COX-2 data.
