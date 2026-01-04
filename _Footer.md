# About This Project
PDAC is notoriously difficult to treat, and it is also known for its very dynamic tumor microenvironment that acts as both a driver for this disease progression and a shelter against possible therapy. In their paper, Werba et al (2023) looked into the effects of chemotherapy on the PDAC tumor microenvironment. I am re-analyzing publicly available data from Werba et al (2023). This paper uses 27 samples from PDAC tumors. In my re-analysis, I removed the liver samples early on because I wanted to focus on the effect of chemotherapy on the TME in the primary PDAC site. 

**Werba et al.** (2023) https://doi.org/10.1038/s41467-023-36296-4


# The Repository Guid

code
├── cellchat.R
├── cell_chat_fun.R
├── doublet_fun.R
├── epithlial_cells_analysis.r
├── infercnv.R
├── main_code.R    (Main scRNA-seq pipeline)
├── old functions.R (The GSEA function)
├── themes.R
 csv
    ├── hg38_gencode_v27.tsv
    ├── moffitt.xlsx
    ├── mofitt.xlsx
    ├── P03_annotations.tsv
    └── ss.xlsx   #sample sheet. 

# Methodology

To focus on the effect of chemotherapy on the tumor microenvironment (TME) in the primary PDAC site, I analyzed 17 PDAC samples taken from the primary sites through resection (n=10) or Endoscopic Ultrasound–guided biopsy (EUS) (n=7), and I completely excluded the samples taken from the liver metastasis (n=10). Detailed sample sheet can be viewed here:  [Sample Sheet](https://github.com/Anyanasazoldyck/Werba-et-all-PDAC/blob/main/csv/ss.xl) 
<img width="1750" height="873" alt="e7e52c77-fe67-4efa-a955-93f86c4f2c4d_1750x873" src="https://github.com/user-attachments/assets/72a3d147-3ce6-4fc5-9c4e-7292ff022727" />

I used the Seurat (version 5.3.0) pipeline to perform the quality control, data integration, dimensionality reduction, and visualize UMAPs using the `Dimplot ()` function. I used DoubletFinder (version 2.0.6) to detect and remove doublets from each sample individually before integration. The samples were then integrated using [RPCA-based integration](https://satijalab.org/seurat/articles/integration_rpca.html). I must note that in the reference paper, Werba et al (2023) use [CCA](https://satijalab.org/seurat/reference/ccaintegration) integration method, and the reason for changing the integration methodology is to preserve the biological differences and to reduce run time. 

Moffitt's signature was used to classify epithelial cells into basal and classical using the `AddModuleScore` function. 
Pathway analysis was performed using ClusterProfiler::GSEA (ClusterProfiler version 4.14.6). Cell-cell communication was explored using the CellChat package (version 2.2.0).


# Key Findings 
All conclusions can be found with more details on my [Substack page](https://substack.com/@nerdychitchat?)

##  Identification of The Major TME Subtypes in PDAC Primary Tumors 

![Plot 1: Identification of the PDAC TME Cell Types](https://github.com/user-attachments/assets/29f557f0-0c32-43da-933c-e445c9f6ba88)

![Plot 2 : Proportions of Cell Types](https://github.com/user-attachments/assets/f708653f-d669-45e4-8d84-c2b2a2a236b9)

## Epithelial cell compartment of PDAC is Heterogenous 
![Plot 3 : epithelial compartment](https://github.com/user-attachments/assets/2f0818c0-bb32-4b97-aa1d-271c94a8d920)
