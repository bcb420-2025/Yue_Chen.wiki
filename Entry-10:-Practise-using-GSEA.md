
1. Preranked file and baderlab gene set were downloaded.
![image](https://github.com/user-attachments/assets/621eb24d-6ddf-4c94-b91d-5ae4fda576c7)
I chose Human_GOBP_AllPathways_noPFOCR_no_GO_iea_Feb_01_2025_symbol.gmt, as it meets the requirement, containing GO biological process, no IEA and pathways.

2. GSEA was downloaded. Files were uploaded.

3. Use the preranked GSEA analysis, and set GSEA parameters as below:
![image](https://github.com/user-attachments/assets/6e237c54-403e-43f9-b3b0-4909d55f608f)

Answer the questions:
1. Explain the reasons for using each of the above parameters.

A: 
- Permutations (1000): Increases the reliability of the results, as it reduces random variation. 
- Minimum gene set size (15): Ensures that very small gene sets are excluded.
- Maximum gene set size (200): Prevents overly broad pathways from dominating the analysis.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? 

Top Mesenchymal Gene Set: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
- NES: 2.58
- ES: 0.86
- p-value: 0.000
- FDR: 0.000
- Leading Edge Genes: 1024
- Top gene associated with this geneset: FBN1 (Fibrillin-1)

Top Immunoreactive Gene Set:
- HALLMARK_INTERFERON_ALPHA_RESPONSE
- NES: -2.90
- ES: -0.86
- p-value: 0.000
- FDR: 0.000
- Leading Edge Genes: 1188
- Top gene associated with this geneset: PROCR (Protein C receptor)



 