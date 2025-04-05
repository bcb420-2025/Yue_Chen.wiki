I checked all my journals, and found myself missing the G-profiler one (forgot to upload). Here I put this journal as the last one, for a make up.

### Part1: Conduct the G-profiler search

![image](https://github.com/user-attachments/assets/4aad8513-274a-41c1-bc05-457aab912b91)

Set the parameters as following: 

![image](https://github.com/user-attachments/assets/69ed1867-3ca9-45e6-810a-5533d1469a28)

Here is the search result:

![image](https://github.com/user-attachments/assets/2345ee0f-a9ed-4ddb-943f-dc3fe15a98c5)
![image](https://github.com/user-attachments/assets/d018fea8-8239-46ac-b029-f4c5c5610618)
![image](https://github.com/user-attachments/assets/8fd5fefa-ba34-4aa8-9879-02ff31c61dc8)


### Part2: Answer the questions

Q: What is the top term returned in each data source?
- GO: Biological Process: Immune response, ID = GO:0006955
- Reactome: Immune System, ID = REAC:R-HSA-168256
- WikiPathways: TYROBP causal network in microglia, ID = WP:WP3945

Q: How many genes are in each of the above genesets returned? 

- GO-Immune response: 2008
- Reactome-Immune System: 151
- WikiPathways-TYROBP causal network in microglia: 60

Q: How many genes from our query are found in the above genesets?
- GO-Immune response: 2079
- Reactome-Immune System: 218
- WikiPathways-TYROBP causal network in microglia: 27

Q: Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes. The top result from each set now changes.
- GO: Biological Process: antigen processing and presentation
- Reactome: Immunoregulatory interactions between a Lymphoid and
- WikiPathways: TYROBP causal network in microglia(no change)

Q: Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Type: Immunoreactive
Reason: The gene list is enriched in immune-related pathways like T cell activation, antigen presentation, and interferon signaling, which are key features of the immunoreactive ovarian cancer subtype.