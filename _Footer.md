# About This Project
PDAC is notoriously difficult to treat, and it is also known for its very dynamic tumor microenvironment that acts as both a driver for this disease progression and a shelter against possible therapy. In their paper, Werba et al (2023) looked into the effects of chemotherapy on the PDAC tumor microenvironment. I am re-analyzing publicly available data from Werba et al (2023). This paper uses 27 samples from PDAC tumors. In my re-analysis, I removed the liver samples early on because I wanted to focus on the effect of chemotherapy on the TME in the primary PDAC site. 

**Werba et al.** (2023) https://doi.org/10.1038/s41467-023-36296-4


# The repository outline is as follows 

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

