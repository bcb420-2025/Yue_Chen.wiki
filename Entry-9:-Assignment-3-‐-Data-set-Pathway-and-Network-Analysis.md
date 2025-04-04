# Project Goal
The goal of Assignment 3 was to perform a non-thresholded gene set enrichment analysis (GSEA) based on my ranked gene list from Assignment 2 (GSE173955), followed by visualization in Cytoscape and interpretation of pathway-level biological relevance.

# 1. GSEA using Ranked Genes
In Assignment 2, I did ORA with p < 0.05 as a threshold, but only got 36 enriched pathways. This time I used GSEA software to analyze my ranked gene list without any threshold. This gave me a more complete picture of the biological changes between AD and control samples.

I used the GSEA desktop application (version 4.3.2) and the Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2025_symbol.gmt gene set from the Bader Lab. My input was a .rnk file from my A2 results between AD and control brain samples.
![image](https://github.com/user-attachments/assets/03494027-a719-4247-b728-40ef8a88db23)

At first, I made some mistakes with the ranking file, and the software crashed. But after checking the format and making sure there was no NA value, it finally worked. I figured out I used .csv file instead of .rnk file, thus cause mistake.

GSEA Parameters were set as:
- Permutations: 1000, for stable NES and FDR scores
- Collapse: No_Collapse, gene symbols were used directly
- Enrichment statistic: Weighted, emphasizes strongly ranked genes
- Max/Min size: 200 / 15, to filter overly large or tiny pathways

Organism: Human (Homo sapiens)

GSEA does not require setting a threshold for significance. This method lets us see broader biological trends that are not limited to the top few genes. It reflects how multiple small changes can cooperate in a pathway.

![image](https://github.com/user-attachments/assets/f96f81a3-2fa9-4460-90b8-9d7345c03ce9)

Example output:

![image](https://github.com/user-attachments/assets/48adc0da-f539-45e3-aba6-57760dd51cff)

These are top pos and top neg:

![image](https://github.com/user-attachments/assets/b16f2c97-7013-499b-a5da-e1e7b25277bc)

![image](https://github.com/user-attachments/assets/c91b1b0f-1ae5-417d-b191-7836e1a9decd)

# 2. Cytoscape Visualization

Files imported:

- gsea_report_for_na_pos.xls
- gsea_report_for_na_neg.xls
- Ranked gene list

Thresholds I used:

- FDR q-value: 0.05

- Similarity: 0.375
![image](https://github.com/user-attachments/assets/74b4e1b6-8915-4e5e-beea-3d334f78c7f4)
![image](https://github.com/user-attachments/assets/093cbae8-284c-4104-a185-25b306835968)

Raw network:
![raw_network](https://github.com/user-attachments/assets/41cc2b94-c73e-4ab9-a38b-1cb484b0e197)\

I tried to modify the p-value cutoff to 0.05, q-value cutoff to 0.001 

![image](https://github.com/user-attachments/assets/84eedce4-c23b-4ca3-a919-07b969ce9ae2)

but seems like it's too strict and causes error:

![image](https://github.com/user-attachments/assets/a5c6361f-883c-4da1-ab15-02d6b16aca6b)

At last I decided to set the values as 0.1 and 0.01
![image](https://github.com/user-attachments/assets/494b4a2e-d595-4dc5-ba66-f2d531d15ad2)

I got 299 nodes and 1166 edges:

![image](https://github.com/user-attachments/assets/91bd312c-65d7-4580-9c6b-446db89ee6a0)

Then I used AutoAnnotate to group similar pathways. I tried to change font size, layout, and to remove overlapping node labels to make it clearer.
![annotate](https://github.com/user-attachments/assets/8e90d668-c326-4ecc-a339-704022c6eee7)

3. Interpretation + post analysis
Some main themes that appeared in my analysis are: Vesicle-mediated transport, Endoplasmic reticulum stress, Pyruvate metabolism, and Chromatin modification. I decided to focuse on the pathway “Negative Regulation of Intracellular Protein Transport”, which included ERLEC1, OS9, and NFKBIA. These genes are involved in stress responses and protein clearance, which are very important in AD.

I chose to find and analyze some transcription factors in the pathway.

By checking some articles, I learned there are following TFs:
- NF-κB and NFKBIA: Discusses how NF-κB is activated by stress and inflammation and its downstream targets like NFKBIA. (https://doi.org/10.1038/sigtrans.2017.23)
- XBP1 and ATF6: A review article explains how ER stress contributes to Alzheimer’s disease by disrupting proteostasis. It highlights XBP1 and ATF6 as two major transcription factors activated by the Unfolded Protein Response (UPR). (https://doi.org/10.1111/jnc.15293)
- TFEB and Lysosomal Pathways: This study shows that activating TFEB, a master regulator of autophagy and lysosomal genes, helps clear tau protein aggregates in mouse brains. (https://doi.org/10.1038/ncomms8159)


