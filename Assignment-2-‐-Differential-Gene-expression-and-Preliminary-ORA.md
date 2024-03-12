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
- I decided to use MA plot because it shows the average expression between the conditions 


### Thresholded over-representation analysis

- GeneTrail for analysis 

### Interpretation

- other studies have also discussed downregulated genes in thalassemia patients 

### References 



***

> *Notes*
* Use the original docker image with tag `:winter-2024-arm64`. Docker significantly slows down the computer
* Make sure that the assignment compile with our docker by running the following command:

`docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename`

same error kept coming up that images don't exist even though they do. I dont know what to do.