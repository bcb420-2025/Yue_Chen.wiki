Time used = 3 hours (20:00-23:00 Feb 20)

Dataset = [GSE173955](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE173955)

Name of the paper = [MUTYH Actively Contributes to Microglial Activation and Impaired Neurogenesis in the Pathogenesis of Alzheimer's Disease](https://pmc.ncbi.nlm.nih.gov/articles/PMC8714343/)

Material  = postmortem brain tissues from three female AD and three female control samples

Goal of the experiment = obtain the expression profiles for both the MUTYH gene and its transcript variants along with their transcripts per million (TPM)


***
# Pathway on data cleaning process:
I tried to pull down all datasets related to this accession.
```
data_set_geoid <- "GSE173955"
gse <- getGEO(data_set_geoid ,GSEMatrix=FALSE)
gse@header$summary
```
I got 20 entities in this process:
![image](https://github.com/user-attachments/assets/7671a1f0-b998-4a76-b0f1-315446f25b27)

I run the following code to check the available files:
```
current_gpl <- names(GPLList(gse))[1]
current_gpl_info <- Meta(getGEO(current_gpl))
sfilenames$fname
```
Three files are available, called "GSE173955_Table_1_gene_level_expression.xlsx" "GSE173955_Table_2_known_transcripts.xlsx"     "GSE173955_Table_3_unknown_transcripts.xlsx".

Downloaded all of them. "GSE173955_Table_2_known_transcripts.xlsx" is opened for cleaning.

Their structures are like:
![image](https://github.com/user-attachments/assets/53e29659-5247-4fb5-be0f-12b790d8fdde)

This dataset compare between 9 ad sample and 9 non ad sample.

To clean up the data, I need to first extract the subcolumns such as start position and end position.

I use the following column names to map the original ones: 
```
colnames(ad_data) <- c("Transcript_ID", "AD_Sample_1", "AD_Sample_2", "AD_Sample_3", "AD_Sample_4", "AD_Sample_5", 
                          "AD_Sample_6", "AD_Sample_7", "AD_Sample_8", "AD_Sample_9", "Mean_AD", "SD_AD",
                          "Non_AD_Sample_1", "Non_AD_Sample_2", "Non_AD_Sample_3", "Non_AD_Sample_4", "Non_AD_Sample_5", 
                          "Non_AD_Sample_6", "Non_AD_Sample_7", "Non_AD_Sample_8", "Non_AD_Sample_9", "Mean_Non_AD", 
                          "SD_Non_AD", "log2_FC", "Avg_abundance_log2CPM", "Likelihood_Ratio", "P_value", "FDR", 
                          "Chromosome", "Location_Start", "Location_End", "Gene_Symbol", "RefSeq_ID")
```
The HUGO symbol is included in the dataset, as the Gene_Symbol column. The next thing I need to do is to cut the outliers.

What is an outlier? An outlier is an observation in a dataset that significantly deviates from the expected range of values.

To detect and remove outliers, I applied the 3 standard deviation (SD) rule:

For each gene’s expression across samples, I calculated:
- Upper Bound = Mean + 3×SD
- Lower Bound = Mean − 3×SD

Any expression value falling outside this range was marked as an outlier.

No outlier was detected.

![image](https://github.com/user-attachments/assets/3c82f71f-c641-455e-9fe0-63c326088734)

Updated 11 Feb:
There are actually 633 outliers detected.
```
genes_with_outliers <- rowSums(outliers) > 0
ad_data_filtered <- ad_data[!genes_with_outliers, ]
```
Outliers are removed.

Updated 11 Feb:
I reviewed the code and triple checked it. No outliers this time. The 633 outliers may be a bug.