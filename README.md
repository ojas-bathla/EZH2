# EZH2 in Breast Cancer: Multi-Database In Silico Analysis

> **Independent undergraduate research project**, Manipal University Jaipur, 2023 – October 2024. Unpublished manuscript draft; not peer-reviewed. All analyses use public web resources.

## Question
How is EZH2 expression related to subtype, survival, cell-cycle activity, transcription factors, miRNAs, lncRNAs and promoter methylation in breast cancer (TCGA-BRCA)?

## Resources used
UALCAN, OncoDB, TIMER 2.0, Broad GDAC Firehose, ENCORI, GEPIA, bc-GenExMiner, TISIDB, GENT2, KM Plotter, CancerSEA, DriverDBv3, TNMplot, miRNet, TACCO, CancerMIRNome, Enrichr.

## Key findings (all correlative)
- EZH2 is higher in tumour than normal tissue, and highest in **ER/PR-negative, basal-like and triple-negative** breast cancer.
- High EZH2 is associated with worse **relapse-free survival (HR 1.5, 95% CI 1.36–1.67)**; OS HR 1.31, DMFS HR 1.45, PPS HR 1.47.
- EZH2 correlates with cell cycle (r = 0.56), DNA repair (0.49), DNA damage (0.43) and proliferation (0.36); **E2F1, E2F2, E2F7 and E2F8** are the most correlated E2F factors.
- Strongest miRNA: **hsa-let-7b-5p** (r = −0.289). Strongest lncRNA: **TMPO-AS1** (r = 0.587).
- The EZH2 promoter is **hypomethylated** in tumours (0.105 vs 0.457; q = 5.2e-30).

## Limitations
Correlation only, no wet-lab validation. Most tools use the same TCGA data, so cross-checking is not independent validation. Survival results are univariable, so EZH2 cannot be called an independent prognostic marker. Proliferation may confound the survival association.

## Next steps
Validate in an independent cohort with a multivariable Cox model (R), test the let-7b-5p / TMPO-AS1 / E2F relationships controlling for proliferation, and plan experimental follow-up in TNBC cell lines.

## Contact
Ojas Bathla · [LinkedIn](https://www.linkedin.com/in/ojas-bathla)
