Time used: 2 hours

Output: a table with experimental value normalized
***

First, I convert my data into a matrix, which only contains the gene identifier and experimental expression value
```
# Convert all sample value to numeric number
ad_data[, grep("AD_Sample|Non_AD_Sample", names(ad_data))] <- 
  lapply(ad_data[, grep("AD_Sample|Non_AD_Sample", names(ad_data))], as.numeric)
# Remove genes with low expression in most samples to reduce noise (low CPM removal)
dge <- DGEList(counts = as.matrix(ad_data[, grep("AD_Sample", names(ad_data))]))
```
I then make the plot on unnormalized data:
- Boxplot:
![boxplot_before](https://github.com/user-attachments/assets/24b3ef9f-8aa2-4f43-9247-207eb15d225e)
- Density plot:
![densityplot_before](https://github.com/user-attachments/assets/96e7cf32-14a9-4e35-94dd-4a1de412d283)
I decide to use CMP to normalize the data. I decide to clean up the genes with low expression in most of the samples to avoid noises. 
```
n_data <- cpm(dge, log = TRUE)
keep_lax <- rowSums(n_data >1) > 9
n_data <- data_matrix[keep_lax,]
```
Plots on normalized data:
- Boxplot
![boxplot_after](https://github.com/user-attachments/assets/084b9b50-59fd-4cc7-a6d5-812c5ffc6243)
- Density plot
![densityplot_after](https://github.com/user-attachments/assets/428e0909-ca65-4f63-aa4c-7241d131d7d6)
