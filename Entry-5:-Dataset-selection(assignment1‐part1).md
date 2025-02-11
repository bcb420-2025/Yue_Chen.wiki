Time used: 4 hours (13:00-14:00 Jan 31) (15:00-17:00 Feb 4) (12:00-13:00 Feb 10)

Topic: leukoderma(vitiligo)

Final dataset selected: [GSE150954](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE150954)

***

My research interests include leukoderma(vitiligo) and senile dementia, and I am trying to analyze datasets related to these conditions.

The goal is to find a RNAseq dataset in GEO with the following requirements:

* with good coverage;
* not much older than ten years (quality!);
* with sufficient numbers of replicates;
* collected under interesting conditions;
* Contains at least 2 classes, or conditions to enable differential expression calculation
* mapped to unique human gene identifiers.
The first prompt I enter was:
```
leukoderma AND "Homo sapiens"[Organism] AND "RNA-Seq" 
```
There are 5 resulting datasets. I am going to look into them to check if it satisfies the criteria one by one.
## Dataset 1: [GSE230661](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE230661)
Paper: https://pubmed.ncbi.nlm.nih.gov/37228396/

* Is about leukoderma; ❌ (The study focuses on immune-related skin conditions, but not explicitly on vitiligo or leukoderma.)
* with good coverage;✅ (Uses RNA-Seq, likely providing comprehensive transcriptomic data.)
* not much older than ten years (quality!);✅ (Published in 2023, well within the timeframe.)
* with sufficient numbers of replicates;✅ (Appears to have a reasonable number of biological replicates.)
* collected under interesting conditions;❓ (Related to immune responses and inflammatory skin diseases, which may provide insights relevant to leukoderma.)
* Contains at least 2 classes, or conditions to enable differential expression calculation;✅ (Likely includes affected vs. control samples)
* mapped to unique human gene identifiers.

❌ Rejected because this not exactly focus on leukoderma.

## Dataset 2: [GSE188603](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE188603)
Paper: N/A

❓ Although it is a very good database talking about gene difference between healthy people and leukoderma patients, no article is related to the dataset. If there is no better database, I'll use this one.

## Dataset 3: [GSE150954](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE150954)
Paper: https://pubmed.ncbi.nlm.nih.gov/32800877/
* Is about leukoderma: ✅ (The study focuses on vitiligo, which is a type of leukoderma.)
* With good coverage: ✅ (Uses RNA-Seq, ensuring a comprehensive transcriptomic profile.)
* Not much older than ten years: ✅ (Published in 2020, within the required timeframe.)
* With sufficient numbers of replicates: ✅ (The dataset includes multiple biological replicates; needs verification in metadata for exact numbers.)
* Collected under interesting conditions: ✅ (Studies immune-related gene expression changes in vitiligo, a relevant biological condition.)
* Contains at least 2 classes, or conditions: ✅ (Vitiligo vs. control samples, enabling differential expression analysis.)
* Mapped to unique human gene identifiers: ✅ (Likely uses Ensembl/Entrez identifiers; needs verification in dataset files.)

This database looks interesting. To further check the validation, I downloaded its Raw counts matrix to check how many data are inside and whether it has a unique identifier or not. The first column contains GeneID, which appears to be Entrez Gene IDs, a standard and unique human gene identifier system.

✅ I decide to use this dataset. 

But I also want to see the other two datasets' performance...

## Dataset 4: [GSE129921](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE129921)
Paper: N/A

❌ Rejected because no paper related.

## Dataset 5: [GSE75698](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE75698)
Paper: https://pubmed.ncbi.nlm.nih.gov/27923061/

❌ Rejected because the dataset contains Rattus norvegicus and Mus musculus, not only Homo sapiens.

I think I have already gotten the satisfying database and there is no need to search for senile dementia.

I'm going to do some coding and work with dataset 3 form now on.

***
Update Feb 20: After reading the entire article and dig into the dataset, I found that this experiment didn't do analysis on mutation, but only focus on the level of expression. This may because study on vitiligo is still very immature. I change my mind to find some more Well-studied and more related to my daily life. Thus, I decide to change the topic to Alzheimer’s Disease.

I need to find a new dataset...

Since my first attempt with vitiligo was unsuccessful, I shifted my focus to Alzheimer’s disease (AD), a neurodegenerative disorder characterized by progressive memory loss and cognitive decline. I wanted to analyze gene expression changes in AD brains compared to healthy controls.

- I again used NCBI GEO to find relevant datasets.

- I searched using: Alzheimer AND "Homo sapiens"[Organism] AND "RNA-Seq" 

I found several datasets but focused on GSE173955, which had the following advantages:

- Has paper related: https://pubmed.ncbi.nlm.nih.gov/34970419/

- Human hippocampus tissue samples (a key brain region affected by AD).

- RNA-Seq-based expression profiling.

- Published recently (2021), ensuring quality and up-to-date sequencing technology.

- Multiple control and AD samples, making it suitable for differential expression analysis.
