

### GSEA
- I ran GSEA within the docker image provided by the professor using the command `docker pull risserlin/workshop_base_image` and followed [tutorial](https://hub.docker.com/r/risserlin/workshop_base_image)

- Followed this [tutorial](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html) to run GSEA within the docker image


### Non-thresholded Gene Set Enrichment Analysis

- For the GMT file i used [Human_GOBP_AllPathways_noPFOCR_no_GO_iea_April_01_2024_symbol.gmt](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_April_01_2024_symbol.gmt) because it is the latest one. 

- In A2, the total number of upregulated genes was 668, while there were a total of 1804 downregulated genes. The non-thresholded GSEA analysis results are in complete contrast as more upregulated genes (3823) were found in a case without a threshold as well as 1578 downregulated genes. 

### Visualize your Gene set Enrichment Analysis in Cytoscape

- I tried running the EM within Cytoscape app through R but it was just not working so I made EM through the app instead of following the [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea_mod3.html) provided

### Interpretation and detailed view of results

- It was a bit tricky to discuss the pathways because the paper does not discuss them in detail therefore I just used other literature and the themes in my EM along with broad pathways mentioned in the paper to interpret. Also, in the paper there is no 'treatment' so I did not do a post-analysis of the main network using specific transcription factors, microRNAs or drugs.


### References


***
> I tried including the previous notebooks in this one but the child command included the entire outside of the collapsable section. So I just saved important plots and tables from the first two assignments and included those instead.

> To make sure the objects ran fine, I loaded them in from my directory. I will upload them to the repo as well. 

