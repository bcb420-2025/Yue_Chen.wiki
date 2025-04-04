Time used = 10 hours (12:00-22:00 Mar 11)

Dataset:
- GSE173955

Name of the paper:
- MUTYH Actively Contributes to Microglial Activation and Impaired Neurogenesis in the Pathogenesis of Alzheimer's Disease

Material:
- Postmortem brain tissues from nine AD and nine control female samples.

Goal of the assignment:
- Identify differentially expressed genes (DEGs) between AD and control samples.
- Perform Over-Representation Analysis (ORA) on upregulated and downregulated gene sets to detect enriched pathways.

***
### Unexpected Issue: Identical FDR Scores
During the analysis, I encountered an unexpected issue where all FDR values were the same (≈ 0.9999). Initially, I assumed this was due to the small sample size and high variability in the dataset. However, as the assignment deadline approached, I decided to verify the results on a different computer.

To my surprise, I found that the FDR scores were actually different on the new computer, which indicated that my previous results contained a computational bug. I realized that my multiple hypothesis correction might not have been applied correctly in the initial run, causing all FDR values to be incorrectly adjusted to nearly 1.

To fix this, I re-ran the Benjamini-Hochberg correction properly, which yielded expected variations in FDR values. This highlights the importance of double-checking results on different systems before submission. (Though I missed the due)

***
# Pathway on Differential Expression Analysis Process
To conduct differential expression analysis, I loaded the normalized data from Assignment 1 and used the edgeR package to compute log fold changes (logFC) and p-values.

## Step 1: Load Data
First, I imported the normalized expression dataset and set Gene_Symbol as row names:
```
normalized_data <- read.csv("~/Yue_Chen/normalized_data.csv")
rownames(normalized_data) <- make.unique(normalized_data$Gene_Symbol)
normalized_data <- normalized_data[,-1]  # Remove first column
```
This dataset contains gene expression values for 9 AD samples and 9 controls.
![image](https://github.com/user-attachments/assets/432c204e-ac81-48f4-8c53-d9744efa8380)

## Step 2: Perform Differential Expression Analysis
I created a DGEList object and appliednormalization:

Then, I computed log fold changes and p-values using the quasi-likelihood method in edgeR.

The result is like:

![image](https://github.com/user-attachments/assets/27fa0a95-6c3a-4396-9ea5-164cb4082565)

## Step 3: Adjust for Multiple Hypothesis Testing
Since multiple testing increases the risk of false positives, I applied Benjamini-Hochberg (BH) FDR correction:

```
results$FDR <- p.adjust(results$PValue, method = "BH")
significant_genes <- results[results$FDR < 0.05, ]
```
After correction, only a few (36) genes remained significant, suggesting that biological variability in the dataset may be high.

For those rows with the same Gene_Symbol name, I annotated them as .1, .2, etc.. When doing database searching, I will then delete the surfix.

## Step 4: Volcano Plot of Differentially Expressed Genes
To visualize the distribution of log fold changes vs. statistical significance, I plotted a volcano plot:
```
results$color <- ifelse(results$PValue > 0.1, "grey", 
                        ifelse(results$PValue < 0.1 & results$FDR > 0.05, "red", "blue"))

blue_genes <- results[results$color == "blue", ]

ggplot(results, aes(x=logFC, y=-log10(PValue), color=color)) +
  geom_point() +
  scale_color_manual(values=c("grey"="grey", "red"="red", "blue"="blue")) +
  theme_minimal() +
  labs(title="Volcano Plot between AD group and Control Group", x="Log Fold Change", y="-log10 P-Value") +
  geom_text_repel(data=blue_genes, aes(label=rownames(blue_genes)), 
                  size=3, color="black", max.overlaps=10)
```
🟦 Genes highlighted in blue are those with p-value < 0.1 and FDR < 0.05. Their gene names are displayed in the plot.
![volcano](https://github.com/user-attachments/assets/81a29241-b0ee-4b26-ba33-3b76f490c01b)

## Step 5: Heatmap of Top Differentially Expressed Genes
I selected genes with p-value < 0.05 and plotted a heatmap:

```
significant_genes_pval <- results[results$PValue < 0.05, ]
top_hits <- rownames(significant_genes_pval)
heatmap_matrix <- as.matrix(DGE$counts[top_hits, ])
ComplexHeatmap::Heatmap(heatmap_matrix, cluster_rows=TRUE, cluster_columns=TRUE, 
                        show_column_names=TRUE, show_row_names=TRUE, 
                        name="Expression", column_title="Samples", row_title="Genes")
```
![heat](https://github.com/user-attachments/assets/b1ae7890-6420-4ec5-ad88-68d1142d5bd7)

Some thoughts: But it seems like the heatmap is too crowded. Should I thinking of only use the top 50? 

Step 6: Over-Representation Analysis (ORA)
After identifying differentially expressed genes, I performed Gene Ontology (GO) enrichment analysis using clusterProfiler.

I got 12 downregulated genes
And 39 upregulated genes

Also I Used GO annotated database and get the following result:
![all](https://github.com/user-attachments/assets/7af0a887-d93d-4ddc-abe3-2209ebbf4035)
![up](https://github.com/user-attachments/assets/73e03ceb-7725-4f30-ae9d-7b47c1c2c99e)
![image](https://github.com/user-attachments/assets/bfaf7b9c-72b4-4ffc-b007-7187b8060a1b)


What I learned from this assignment:

- Checking for computational errors: The identical FDR scores issue was only discovered when I switched computers. This could have led to major misinterpretations in my findings. (And it really did) I should seek for help as I found the issue.
- Using multiple hypothesis correction carefully: Even after correction, most genes were not significant, suggesting the dataset had a high variability or lacked statistical power. Don't apply some degree of cut off before putting the entire data under BH correction.
- Double-checking key results: The last-minute bug discovery emphasized the need to validate findings on multiple machines or software versions before making conclusions. Some important conclusion was made with the incorrect result, I was just try to align the result, to make it looks have more sense.