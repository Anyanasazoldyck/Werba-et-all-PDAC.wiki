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

## Epithelial cell compartment of PDAC is heterogeneous, unlike the associated TME
Tumor-associated microenvironments are more similar across samples compared to the epithelial compartment. This may indicate that it is more feasible to target the tumor microenvironment in PDAC.
![Plot 3 : epithelial cell compartment](https://github.com/user-attachments/assets/1d3b5c83-3225-446a-97f4-26eea80e7982)
![Plot 4 : epithelial cell compartment](https://github.com/user-attachments/assets/c2b05279-8465-43d3-9fd8-782634857ff2)


## Classification of the epithelial cell compartment into Basal and Classical. 
 I have used AddModuleScore() to classify cancer cells into Classical and Basal types based on their transcriptional profile using the genes mentioned in this study (Moffitt et al.,2015). All samples were a mix of basal and classical subtypes except for P08, which was entirely made of the classic subtype (Similar to the reference study).When dividing the samples based on their exposure to chemotherapy into naive and treated, at first glance, it appears that the treated samples contain more basal-type cells. However, upon closer examination, most of the basal cells in the treated samples came from a single sample (P03). After removing this sample and recreating the plots, naive and treated cells show very similar distributions of Moffitt subtypes.

![Plot 5 : epithelial compartment](https://github.com/user-attachments/assets/2f0818c0-bb32-4b97-aa1d-271c94a8d920)
![alt](https://github.com/user-attachments/assets/3d5d3ae5-cb4f-47ca-ab07-3306092b05a7)

## Treated cancer cells have increased angiogenesis. 
GSEA analysis using hallmark gene collection as a reference revealed that chemotherapy results in increased angiogenesis in cancer cells (Similar to the reference study). I used p.adjust<0.05 to consider the pathway significant.
![alt](https://github.com/user-attachments/assets/11e4c9a6-3288-4180-a795-086398b7dd5c)

##Cell-Cell interaction 
CellChat analysis revealed that chemotherapy treatment attenuated cell–cell communication between epithelial cells and both lymphoid and myeloid compartments. In contrast, interactions between epithelial cells and cancer-associated fibroblasts (CAFs) were enhanced following treatment. Notably, several signaling pathways—including FGF, CALCR, IGF, OSM, and KLK—emerged exclusively in the treatment cohort and were absent in the naive (untreated) group.


![alt](https://github.com/user-attachments/assets/0f4b437b-5ab8-42ab-99c0-c66265d6e435)
![alt](https://github.com/user-attachments/assets/537d22c0-220f-4d90-9faf-f688bbb20adb)

