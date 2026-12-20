# SWYNEX Internship – Task 4: Complete Bioinformatics Report

## Project Title
**Data Cleaning, Sample Distribution and Visualization of a Breast Cancer RNA-seq Dataset (GSE58135)**

## Project Overview
This project presents a bioinformatics report based on the publicly available breast cancer dataset GSE58135, obtained from the NCBI Gene Expression Omnibus (GEO) database.

The project focuses on examining biological sample metadata, performing basic data quality assessment, visualizing sample distribution and interpreting the results using Python-based computational methods.

## Dataset Information
- **Dataset:** GSE58135
- **Database:** NCBI Gene Expression Omnibus (GEO)
- **Organism:** Homo sapiens
- **Experiment Type:** Expression profiling by high-throughput sequencing (RNA-seq)
- **Total Samples:** 168
- **Metadata Columns:** 40

## Research Question
What is the distribution and composition of different biological sample categories in GSE58135, and how can Python-based data cleaning and visualization help interpret its sample metadata?

## Methods
The following procedures were performed:

1. Selection of a publicly available breast cancer RNA-seq dataset.
2. Retrieval and examination of sample metadata.
3. Data loading and exploration using Python and Pandas.
4. Missing value and duplicate sample identifier assessment.
5. Sample category identification and frequency analysis.
6. Visualization using Matplotlib.
7. Interpretation of results and documentation of limitations.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Spyder IDE
- Anaconda

## Key Results
The analysis identified six biological sample categories:

| Sample Category | Sample Count |
|---|---:|
| ER-positive primary tumours | 42 |
| TNBC primary tumours | 42 |
| Uninvolved tissue adjacent to ER-positive tumours | 30 |
| Breast cancer cell lines | 28 |
| Uninvolved tissue adjacent to TNBC tumours | 21 |
| Normal breast tissue from reduction mammoplasty | 5 |
| **Total** | **168** |

The examined cleaned metadata contained no missing values or duplicate sample identifiers.

## Visualizations
Two visualizations were generated:

1. Horizontal bar chart showing the distribution of biological sample categories.
2. Donut chart showing the percentage composition of the sample categories.

Both figures are available in the `figures` folder.

## Limitations
This project focuses on sample metadata analysis and descriptive visualization.

It does not include:
- Raw RNA-seq sequencing read analysis.
- Gene expression quantification.
- Differential gene expression analysis.
- Biomarker identification or validation.
- Statistical significance testing.

## Repository Structure
```text
SWYNEX-Bioinformatics-Report-Task4/
├── figures/
│   ├── Sample_Distribution_Task3.png
│   └── Sample_Composition.png
├── report/
│   ├── GSE58135_Bioinformatics_Analysis_Report.docx
│   └── GSE58135_Bioinformatics_Analysis_Report.pdf
└── README.md
```

## Conclusion
This project demonstrates the use of Python-based bioinformatics techniques for organizing, examining and visualizing biological sample metadata.

It provides practical experience in working with publicly available biological datasets and interpreting their composition while recognizing the limitations of metadata-based analysis.

## References
1. Varley et al. (2014). Recurrent read-through fusion transcripts in breast cancer. *Breast Cancer Research and Treatment*, 146(2), 287–297. https://doi.org/10.1007/s10549-014-3019-2
2. NCBI GEO – GSE58135: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE58135
3. Pandas Documentation: https://pandas.pydata.org/
4. NumPy Documentation: https://numpy.org/
5. Matplotlib Documentation: https://matplotlib.org/
