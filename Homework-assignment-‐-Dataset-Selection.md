### Dataset - Status: Approved
Utilized suggested filters to browse β-thalassemia studies. 
* [GSE117221: Gender-specific transcriptional profiles identified in β-thalassemia patients](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/gds/?term=GSE117221[Accession])
  * Organism: Homo Sapien
  * Expression type: Expression profiling by high throughput sequencing
  * [Citation](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/pmc/articles/PMC8018115/)
  * Sample size: 49

### Readings

**Normalization and RNA Seq**

The readings provide an overview of improving analysis techniques concerning RNA sequencing. This is crucial because each human sample in general has 20-30 million components. Thus, indicating the necessity for efficient analysis techniques while minimizing errors and biases. Furthermore, advancements can contribute to a variety of fields including pharmacology, immunology, public health sectors etc (Anders et al., 2013). Anders et al. (2013)  discuss the use of R and Bioconductor software for gene analysis. Their protocol has significantly reduced the computation time window to less than an hour for data sets with 4-10 samples. Again, this is important because each sample can include 20-30 million components (Robinson & Oshlack, 2010). In terms of computational techniques, Robinson & Oshlack (2010) present the Trimmed Mean of M-values (TMM) normalization as a technique to minimize technical errors. The technique utilizes normalization of data while accounting for variability in the data (Robinson & Oshlack, 2010). Again, the role of normalization is highlighted by Evans et al. (2018) as it works to minimize false assumptions and positives in the expression. The assumptions about the data are crucial to ensure that end result expression is accurately aligned with the raw data (Evans et al., 2018). If assumptions are violated then they should be acknowledged when presenting results and drawing conclusions (Evans et al., 2018). In conclusion, the importance of reproducibility was highlighted similar to previous lectures. For this assignment, Docker will be at the very foundation to ensure that our analysis is reproducible. Another respect for reproducibility is the availability of data. Therefore, selecting a dataset that is readily available is necessary. 







> ***References***

> Anders, S., McCarthy, D. J., Chen, Y., Okoniewski, M., Smyth, G. K., Huber, W., & Robinson, M. D. (2013). Count-based differential expression analysis of RNA sequencing data using R and Bioconductor. Nature Protocols, 8(9), Article 9. https://doi.org/10.1038/nprot.2013.099

> Evans, C., Hardin, J., & Stoebel, D. M. (2018). Selecting between-sample RNA-Seq normalization methods from the perspective of their 
>      assumptions. Briefings in Bioinformatics, 19(5), 776–792. https://doi.org/10.1093/bib/bbx008

> Robinson, M. D., & Oshlack, A. (2010). A scaling normalization method for differential expression analysis of RNA-seq data. Genome Biology, 
>      11(3), R25. https://doi.org/10.1186/gb-2010-11-3-r25


