### Dataset - Status: Approved
Utilized suggested filters to browse β-thalassemia studies. 
* [GSE117221: Gender-specific transcriptional profiles identified in β-thalassemia patients](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/geo/query/acc.cgi?acc=GSE117221)
  * Organism: Homo Sapien
  * Expression type: Expression profiling by high throughput sequencing
  * [Citation](https://www-ncbi-nlm-nih-gov.myaccess.library.utoronto.ca/pmc/articles/PMC8018115/)
  * Sample size: 49

***

### Report Formatting
* Utilized following functions to improve aesthetics. Functions were obtained from the R Markdown: The Definitive Guide (Xie et al., 2023). 
+ `smooth_scroll: true` smoother navigation to sections
+ `toc_float: true ` creates a floating TOC on the side of the report


### Introduction


### Differential Gene Expression
- The following warning kept coming up when I tried to estimate dispersion `d2 <- estimateDisp(d2, model_design)
Warning: No residual df: setting dispersion to NA`

- To overcome this, I specified my condition type into broad categories meaning that they were mainly classified as TM, TI and H. This seemed to solve the issue.

- Since there are three conditions (H, TM, TI), In this assignment H (control) and TM will be compared. This is because Nanou et al. (2021) found more deviated expression of genes between healthy and TM patients. Furthermore, the lack of difference between TM and TI was determined because most differentially expressed genes in TI were also found in TM (Nanou et al., 2021).

- In order to find genes of interest we can look at genes that have the highest statistical significance as well topTags obtained from differential expression. The top genes came out to be OTOAP1, NIPAL4, FAM177B, SESN2, and NUPR1 for both p <0.05 and FDR <0.05 thresholds. 
- I decided to use MA plot because it shows the average expression between the conditions and top 5 genes are represented. 


### Thresholded over-representation analysis

- GeneTrail for analysis 
- There were a lot more downregulated genes than upregulated genes. The heat map was mainly blue in colour. This was consistent with the paper's findings as well (Nanou et al., 2021). 

### Interpretation

- other studies have also discussed downregulated genes in thalassemia patients (Hossain et al., 2017). 
- Inhibitions of certain genes sets and pathways are present in TM patients and the greater number of downregulated genes exhibits that (Nanou et al., 2021). 


### References 
> Anders, S., McCarthy, D. J., Chen, Y., Okoniewski, M., Smyth, G. K., Huber, W., & Robinson, M. D. (2013). Count-based differential expression analysis of RNA sequencing data using R and Bioconductor. _Nature Protocols_, 8(9), Article 9. https://doi.org/10.1038/nprot.2013.099

> ComplexHeatmap. (n.d.). _Bioconductor_. Retrieved March 12, 2024, from http://bioconductor.org/packages/ComplexHeatmap/

> Durinck, S., Moreau, Y., Kasprzyk, A., Davis, S., De Moor, B., Brazma, A., & Huber, W. (2005). BioMart and Bioconductor: A powerful link between biological databases and microarray data analysis. _Bioinformatics_, 21(16), 3439–3440. https://doi.org/10.1093/bioinformatics/bti525

> Geistlinger, L., Csaba, G., Santarelli, M., Ramos, M., Schiffer, L., Turaga, N., Law, C., Davis, S., Carey, V., Morgan, M., Zimmer, R., & Waldron, L. (2021). Toward a gold standard for benchmarking gene set enrichment analysis. _Briefings in Bioinformatics_, 22(1), 545–556. https://doi.org/10.1093/bib/bbz158

> Hossain, M. S., Raheem, E., Sultana, T. A., Ferdous, S., Nahar, N., Islam, S., Arifuzzaman, M., Razzaque, M. A., Alam, R., Aziz, S., Khatun, H., Rahim, A., & Morshed, M. (2017). Thalassemias in South Asia: Clinical lessons learnt from Bangladesh. _Orphanet Journal of Rare Diseases_, 12, 93. https://doi.org/10.1186/s13023-017-0643-z

> Nanou, A., Toumpeki, C., Fanis, P., Bianchi, N., Cosenza, L. C., Zuccato, C., Sentis, G., Giagkas, G., Stephanou, C., Phylactides, M., Christou, S., Hadjigavriel, M., Sitarou, M., Lederer, C. W., Gambari, R., Kleanthous, M., & Katsantoni, E. (2021). Sex-specific transcriptional profiles identified in β-thalassemia patients. _Haematologica_, 106(4), 1207–1211. https://doi.org/10.3324/haematol.2020.248013

> R: MA-plot of a differential testing result. (n.d.). Retrieved March 11, 2024, from https://search.r-project.org/CRAN/refmans/RNAseqQC/html/plot_ma.html

> Ritchie, M. E., Phipson, B., Wu, D., Hu, Y., Law, C. W., Shi, W., & Smyth, G. K. (2015). Limma powers differential expression analyses for RNA-sequencing and microarray studies. _Nucleic Acids Research_, 43(7), e47. https://doi.org/10.1093/nar/gkv007

> Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: A Bioconductor package for differential expression analysis of digital gene expression data. _Bioinformatics_, 26(1), 139–140. https://doi.org/10.1093/bioinformatics/btp616

> Taghavifar, F., Hamid, M., & Shariati, G. (2019). Gene expression in blood from an individual with β‐thalassemia: An RNA sequence analysis. _Molecular Genetics & Genomic Medicine_, 7(7), e00740. https://doi.org/10.1002/mgg3.740

> Wadi, L., Meyer, M., Weiser, J., Stein, L. D., & Reimand, J. (2016). Impact of outdated gene annotations on pathway enrichment analysis. _Nature Methods_, 13(9), 705–706. https://doi.org/10.1038/nmeth.3963

> Xie  aut, Y., cre, Sarma, A., Vogt, A., Andrew, A., Zvoleff, A., Al-Zubaidi, A., http://www.andre-simon.de), A. S. (the C. files under inst/themes/ were derived from the H. package, Atkins, A., Wolen, A., Manton, A., Yasumoto, A., Baumer, B., Diggs, B., Zhang, B., Yapparov, B., Pereira, C., Dervieux, C., Hall, D., … PBC. (2023). knitr: A General-Purpose Package for Dynamic Report Generation in R (1.45) [Computer software]. https://cran.r-project.org/web/packages/knitr/index.html

> Xie, Y., Allaire, J. J., & Grolemund, G. (2023). R Markdown: The Definitive Guide. _Chapman & Hall/CRC_. https://bookdown.org/yihui/rmarkdown/html-document.html

> Yunshun Chen, Lizhong Chen, Aaron T. L. Lun, Pedro L. Baldoni, & Gordon K. Smyth. (2024). edgeR 4.0: Powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets. _bioRxiv_, 2024.01.21.576131. https://doi.org/10.1101/2024.01.21.576131


***

> *Notes*
* Use the original docker image with tag `:winter-2024-arm64`. Docker significantly slows down the computer
* Make sure that the assignment compile with our docker by running the following command:

`docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename`

same error kept coming up that images don't exist even though they do. I dont know what to do.