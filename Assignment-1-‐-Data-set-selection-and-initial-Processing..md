### Dataset - Status: Approved
Utilized suggested filters to browse β-thalassemia studies. 
* [GSE117221: Gender-specific transcriptional profiles identified in β-thalassemia patients](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE117221)
  * Organism: Homo Sapien
  * Expression type: Expression profiling by high throughput sequencing
  * [Citation](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/pmc/articles/PMC8018115/)
  * Sample size: 49

***

#### Testing 
Before starting anything, I tested if I could use R studio outside of Docker and see if the notebook was compatible within it. I used the docker image provided by the instructor from the original setup. It worked. 


### Report Formatting
* Utilized following functions to improve aesthetics. Functions were obtained from the R Markdown: The Definitive Guide (Xie et al., 2023). 
+ `smooth_scroll: true` smoother navigation to sections
+ `toc_float: true ` creates a floating TOC on the side of the report


***

### Clean the data and map to HUGO symbols

1. **Download the data**
+ I had to untar the tar (zip file) for the raw data. The original supplementary files were already cleaned up and normalized. 
+ The data intake ran fine however the supplementary files were scattered. This means that each sample has separate files for all three conditions (TM, TI, H). All files were joined together into a main dataset matrix by the first column as advised by the professor.  
2. **Assess the data** 
+ The data was already pretty neat however, the column names for the sample had to be changed.
3. **Map the data**
+ One issue was that the gene IDs were not present in a sense that they had no prefix to determine whether ensemble or some other function could be used to map. The dataset already had mapped gene names. 
+ The professor presented new options released by GEO which allowed us to get a better version with IDs. I used the following query to map the symbols.
+ `id_conversion <- getBM(attributes = c("entrezgene_id","hgnc_symbol"),
                            filters = c("entrezgene_id"),
                            values = gene_id,
                            mart = ensembl)`
+ Because new data was introduced later, I have kept the code chunks from the old data however their output was blocked so they will not run. 


### **Apply Normalization**
+ TMM normalization

### **Report Submission**

Link to report: 

> **References**

> Anders, S., McCarthy, D. J., Chen, Y., Okoniewski, M., Smyth, G. K., Huber, W., & Robinson, M. D. (2013). Count-based differential 
          expression analysis of RNA sequencing data using R and Bioconductor. *Nature Protocols*, 8(9), Article 9. 
          https://doi.org/10.1038/nprot.2013.099

> Davis S, Meltzer P (2007). GEOquery: a bridge between the Gene Expression Omnibus (GEO) and BioConductor. *Bioinformatics*, 14, 1846–1847. 
          https://doi.org/doi:10.18129/B9.bioc.GEOquery

> Evans, C., Hardin, J., & Stoebel, D. M. (2018). Selecting between-sample RNA-Seq normalization methods from the perspective of their 
          assumptions. *Briefings in Bioinformatics*, 19(5), 776–792. https://doi.org/10.1093/bib/bbx008

> Hossain, M. S., Raheem, E., Sultana, T. A., Ferdous, S., Nahar, N., Islam, S., Arifuzzaman, M., Razzaque, M. A., Alam, R., Aziz, S., Khatun, 
          H., Rahim, A., & Morshed, M. (2017). Thalassemias in South Asia: Clinical lessons learnt from Bangladesh. *Orphanet Journal of Rare 
          Diseases*, 12, 93. https://doi.org/10.1186/s13023-017-0643-z


> Robinson, M. D., & Oshlack, A. (2010). A scaling normalization method for differential expression analysis of RNA-seq data. *Genome Biology* 
          , 11(3), R25. https://doi.org/10.1186/gb-2010-11-3-r25


> Xie, Y., Allaire, J. J., & Grolemund, G. (2023). R Markdown: The Definitive Guide. *Chapman & Hall/CRC*. 
           https://bookdown.org/yihui/rmarkdown/html-document.html


***

> *Notes*
* It was easier to use the original docker image with tag `:winter-2024-arm64`. Docker significantly slows down the computer