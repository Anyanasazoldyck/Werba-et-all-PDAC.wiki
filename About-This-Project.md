# About This Project
PDAC is notoriously difficult to treat, and it is also known for its very dynamic tumor microenvironment that acts as both a driver for this disease progression and a shelter against possible therapy. In their paper, Werba et al (2023) looked into the effects of chemotherapy on the PDAC tumor microenvironment. I am re-analyzing publicly available data from Werba et al (2023). This paper uses 27 samples from PDAC tumors. In my re-analysis, I removed the liver samples early on because I wanted to focus on the effect of chemotherapy on the TME in the primary PDAC site. 

**Werba et al.** (2023) https://doi.org/10.1038/s41467-023-36296-4


# The repository outline is as follows 

├───code\
│     
│       cellchat.R
│       cell_chat_fun.R
│       doublet_fun.R
│       epithlial_cells_analysis.r
│       infercnv.R
│       main_code.R                     # Main code that involves the SCRNA-seq pipeline from loading the data to pathway analysis. 
│       old functions.R                 # The function used to generate GSEA results. 
│       themes.R
│
├───csv
│       hg38_gencode_v27.tsv
│       moffitt.xlsx
│       mofitt.xlsx
│       P03_annotations.tsv
│       ss.xlsx                        # Sample Sheet. 
