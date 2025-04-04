Time used: 2 hours

Annotation source: Ensembl
***
## 1. What sort of data is it? What sort of information does it offer us?
The Ensembl dataset is a well-established resource that provides comprehensive gene annotation data. It includes information about gene function, pathway, genomic location, protein domains, and regulatory elements. Additionally, it links to disease databases such as ClinVar and OMIM, offering insights into gene-disease associations. Ensembl also provides transcript sequences, protein structure information, and evolutionary data such as orthology and paralogy relationships. This dataset is widely used in genetic research and bioinformatics.
## 2. When and where was is published?
Ensembl was launched in 1999 as a joint project between the [European Bioinformatics Institute (EMBL-EBI)](https://www.ebi.ac.uk/) and the [Wellcome Trust Sanger Institute](https://www.sanger.ac.uk/). It was created to provide a reliable and accessible source of genomic data, particularly as genome sequencing projects became more common.
## 3. Is this annotation dataset regularly updated, or is it a static resource?
Yes, Ensembl is updated approximately every three months. 
## 4. Where can I find this data?
The Ensembl dataset is free and can be accessed through this link: https://useast.ensembl.org/index.html
## 5. How is the data formatted and released? Does it exist in some sort of standard file format?
Ensembl provides gene annotation and sequence data in multiple standard formats:
- FASTA: A widely used format for storing nucleotide and protein sequences in a simple, text-based structure.
- GTF: A tab-delimited format used to store gene structure annotations.
- GFF and GFF3: Formats used to describe genomic features, with GFF3 being the latest version supporting additional metadata.
- BED: A compact format for storing genomic regions and annotations.
- CSV / TSV: Used for structured tabular data.
- EMBL and GenBank: Flat file formats for genome sequences and annotations, compatible with major biological databases.
- PIP formats: Includes Pipmaker/zPicture format and Vista format for visualizing sequence alignments.

Ensembl data is available through direct downloads, BioMart, and REST API, making it accessible for various research applications. These formats ensure compatibility with major bioinformatics tools and databases.
## 6. What identifiers are associated with these annotations?
The identifiers used in Ensembl depend on the annotation source. Ensembl primarily assigns Ensembl Gene IDs (e.g., ENSG00000139618, for BRCA2).