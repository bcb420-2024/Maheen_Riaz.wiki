

### GSEA
- I ran GSEA within the docker image provided by the professor using the command `docker pull risserlin/workshop_base_image` and followed [tutorial](https://hub.docker.com/r/risserlin/workshop_base_image)

- Followed this [tutorial](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html) to run GSEA within the docker image


### Non-thresholded Gene Set Enrichment Analysis

- For the GMT file i used [Human_GOBP_AllPathways_noPFOCR_no_GO_iea_April_01_2024_symbol.gmt](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_April_01_2024_symbol.gmt) because it is the latest one. 

- In A2, the total number of upregulated genes was 668, while there were a total of 1804 downregulated genes. The non-thresholded GSEA analysis results are in complete contrast as more upregulated genes (3823) were found in a case without a threshold as well as 1578 downregulated genes. 

- Non-thresholded GSEA was used meaning that all ranked genes will be analysed between Healthy vs TM patients (Reimand et al., 2019). Human_GOBP_AllPathways_noPFOCR_no_GO_iea_April_01_2024_symbol.gmt was used as it was the latest one available on baderlab genesets. Furthremore, GSEA_4.3.3 was used within R. - maximum geneset size of 200 - minimum geneset size of 15

### Visualize your Gene set Enrichment Analysis in Cytoscape

- I tried running the EM within Cytoscape app through R but it was just not working so I made EM through the app instead of following the [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea_mod3.html) provided

- Constructed an Enrichment Map (EM) in Cytoscape app
   - Cut-Off Values: - P-value: 1.0 - FDR Q-value: 1.0E-4 - Jaccard Overlap Combined: 0.375 Test used: Jaccard Overlap Combined Index (k constant = 0.5)

- Data Sets: - GSEA Map - Gene Sets File: …/BCB420/Human_GOBP_AllPathways_noPFOCR_no_GO_iea_April_01_2024_symbol.gmt 
- Data Files: 
    - …/HvsTM.GseaPreranked.1712095575634/gsea_report_for_na_pos_1712095575634.tsv 
     - …/HvsTM.GseaPreranked.1712095575634/gsea_report_for_na_neg_1712095575634.tsv 
    - Expression File: …/BCB420/gsea_output.txt - Ranks File: …/edb/gene_rnk.rnk 

   - Positive Phenotype: UP 
   - Negative Phenotype: DOWN

### Interpretation and detailed view of results

- Nanou et al.(2021) found that most genes were down regulated and the results in this assignment are consistent to it meaning that genes responsible for cellular and biological mechanism are overly downregulated in TM patients. However, the non-thresholded results found a greater number of up regulated genes than down regulated genes. Therefore, indicating that the more upregulated genes were able to pass the analysis without the presence of a threshold. 

- It was a bit tricky to discuss the pathways because the paper does not discuss them in detail therefore I just used other literature and the themes in my EM along with broad pathways mentioned in the paper to interpret. Also, in the paper there is no 'treatment' so I did not do a post-analysis of the main network using specific transcription factors, microRNAs or drugs.
- I decided to use the NES vs Significance plot for one of the visualizations because it exhibited high enrichment along with statistical significance. 
- I also chose to do a cluster thematic enrichment map of GSEA Results within Cytoscape using GeneMANIA. It was through this [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gsea_mod3.html)
- I also did STRING EM of GSEA results just to see what it would be like. Its included in the report (Figure 4). I am not sure how the map pathways in the tutorial are so neat but mine is very crowded. 




### References

> Anders, S., McCarthy, D. J., Chen, Y., Okoniewski, M., Smyth, G. K., Huber, W., & Robinson, M. D. (2013). Count-based differential expression analysis of RNA sequencing data using R and Bioconductor. *Nature Protocols, 8*(9), Article 9. [https://doi.org/10.1038/nprot.2013.099](https://doi.org/10.1038/nprot.2013.099)


> ComplexHeatmap. (n.d.). Bioconductor. Retrieved March 12, 2024, from [http://bioconductor.org/packages/ComplexHeatmap/](http://bioconductor.org/packages/ComplexHeatmap/)


> Durinck, S., Moreau, Y., Kasprzyk, A., Davis, S., De Moor, B., Brazma, A., & Huber, W. (2005). BioMart and Bioconductor: A powerful link between biological databases and microarray data analysis. *Bioinformatics, 21*(16), 3439–3440. [https://doi.org/10.1093/bioinformatics/bti525](https://doi.org/10.1093/bioinformatics/bti525)


> Geistlinger, L., Csaba, G., Santarelli, M., Ramos, M., Schiffer, L., Turaga, N., Law, C., Davis, S., Carey, V., Morgan, M., Zimmer, R., & Waldron, L. (2021). Toward a gold standard for benchmarking gene set enrichment analysis. *Briefings in Bioinformatics, 22*(1), 545–556. [https://doi.org/10.1093/bib/bbz158](https://doi.org/10.1093/bib/bbz158)


> Hossain, M. S., Raheem, E., Sultana, T. A., Ferdous, S., Nahar, N., Islam, S., Arifuzzaman, M., Razzaque, M. A., Alam, R., Aziz, S., Khatun, H., Rahim, A., & Morshed, M. (2017). Thalassemias in South Asia: Clinical lessons learnt from Bangladesh. *Orphanet Journal of Rare Diseases, 12*, 93. [https://doi.org/10.1186/s13023-017-0643-z](https://doi.org/10.1186/s13023-017-0643-z)


> Nanou, A., Toumpeki, C., Fanis, P., Bianchi, N., Cosenza, L. C., Zuccato, C., Sentis, G., Giagkas, G., Stephanou, C., Phylactides, M., Christou, S., Hadjigavriel, M., Sitarou, M., Lederer, C. W., Gambari, R., Kleanthous, M., & Katsantoni, E. (2021). Sex-specific transcriptional profiles identified in β-thalassemia patients. *Haematologica, 106*(4), 1207–1211. [https://doi.org/10.3324/haematol.2020.248013](https://doi.org/10.3324/haematol.2020.248013)


> Pico, A., Muetze, T., & Shannon, P. (n.d.). RCy3. Bioconductor. Retrieved April 3, 2024, from [http://bioconductor.org/packages/RCy3/](http://bioconductor.org/packages/RCy3/)


> R: MA-plot of a differential testing result. (n.d.). Retrieved March 11, 2024, from [https://search.r-project.org/CRAN/refmans/RNAseqQC/html/plot_ma.html](https://search.r-project.org/CRAN/refmans/RNAseqQC/html/plot_ma.html)


> Reimand, J., Isserlin, R., Voisin, V., Kucera, M., Tannus-Lopes, C., Rostamianfar, A., Wadi, L., Meyer, M., Wong, J., Xu, C., Merico, D., & Bader, G. D. (2019). Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. *Nature Protocols, 14*(2), 482–517. [https://doi.org/10.1038/s41596-018-0103-9](https://doi.org/10.1038/s41596-018-0103-9)


> Ritchie, M. E., Phipson, B., Wu, D., Hu, Y., Law, C. W., Shi, W., & Smyth, G. K. (2015). Limma powers differential expression analyses for RNA-sequencing and microarray studies. *Nucleic Acids Research, 43*(7), e47. [https://doi.org/10.1093/nar/gkv007](https://doi.org/10.1093/nar/gkv007)


> Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: A Bioconductor package for differential expression analysis of digital gene expression data. *Bioinformatics, 26*(1), 139–140. [https://doi.org/10.1093/bioinformatics/btp616](https://doi.org/10.1093/bioinformatics/btp616) since 2013), C. T. (de facto maintainer, & Lang, D. T. (2024a). RCurl: General Network (HTTP/FTP/...) Client Interface for R (1.98-1.14) [Computer software]. [https://cran.r-project.org/web/packages/RCurl/index.html](https://cran.r-project.org/web/packages/RCurl/index.html since 2013)


> Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. *Proceedings of the National Academy of Sciences, 102*(43), 15545–15550. [https://doi.org/10.1073/pnas.0506580102](https://doi.org/10.1073/pnas.0506580102)


> Taghavifar, F., Hamid, M., & Shariati, G. (2019). Gene expression in blood from an individual with β‐thalassemia: An RNA sequence analysis. *Molecular Genetics & Genomic Medicine, 7*(7), e00740. [https://doi.org/10.1002/mgg3.740](https://doi.org/10.1002/mgg3.740)


> Voskou, S., Aslan, M., Fanis, P., Phylactides, M., & Kleanthous, M. (2015). Oxidative stress in β-thalassaemia and sickle cell disease. *Redox Biology, 6*, 226–239. [https://doi.org/10.1016/j.redox.2015.07.018](https://doi.org/10.1016/j.redox.2015.07.018)


> Wadi, L., Meyer, M., Weiser, J., Stein, L. D., & Reimand, J. (2016). Impact of outdated gene annotations on pathway enrichment analysis. *Nature Methods, 13*(9), 705–706. [https://doi.org/10.1038/nmeth.3963](https://doi.org/10.1038/nmeth.3963)


> Wickham, H., Chang, W., Henry, L., Pedersen, T. L., Takahashi, K., Wilke, C., Woo, K., Yutani, H., Dunnington, D., Brand, T. van den, Posit, & PBC. (2024). ggplot2: Create Elegant Data Visualisations Using the Grammar of Graphics (3.5.0) [Computer software]. [https://cran.r-project.org/web/packages/ggplot2/index.html](https://cran.r-project.org/web/packages/ggplot2/index.html)


> Wickham, H., François, R., Henry, L., Müller, K., Vaughan, D., Software, P., & PBC. (2023). dplyr: A Grammar of Data Manipulation (1.1.4) [Computer software]. [https://cran.r-project.org/web/packages/dplyr/index.html](https://cran.r-project.org/web/packages/dplyr/index.html)


> Xie  aut, Y., cre, Sarma, A., Vogt, A., Andrew, A., Zvoleff, A., Al-Zubaidi, A., http://www.andre-simon.de), A. S. (the C. files under inst/themes/ were derived from the H. package, Atkins, A., Wolen, A., Manton, A., Yasumoto, A., Baumer, B., Diggs, B., Zhang, B., Yapparov, B., Pereira, C., Dervieux, C., Hall, D., … PBC. (2023). knitr: A General-Purpose Package for Dynamic Report Generation in R (1.45) [Computer software]. [https://cran.r-project.org/web/packages/knitr/index.html](https://cran.r-project.org/web/packages/knitr/index.html)


> Xie, Y., Allaire, J. J., & Grolemund, G. (2023). *R Markdown: The Definitive Guide*. Chapman & Hall/CRC. [https://bookdown.org/yihui/rmarkdown/html-document.html](https://bookdown.org/yihui/rmarkdown/html-document.html)


> Yunshun Chen, Lizhong Chen, Aaron T. L. Lun, Pedro L. Baldoni, & Gordon K. Smyth. (2024). edgeR 4.0: Powerful differential analysis of sequencing data with expanded functionality and improved support for small counts and larger datasets. *bioRxiv, 2024.01.21.576131*. [https://doi.org/10.1101/2024.01.21.576131](https://doi.org/10.1101/2024.01.21.576131)


> Zhu  aut, H., cre, Travison, T., Tsai, T., Beasley, W., Xie, Y., Yu, G., Laurent, S., Shepherd, R., Sidi, Y., Salzer, B., Gui, G., Fan, Y., Murdoch, D., Arel-Bundock, V., & Evans, B. (2024). kableExtra: Construct Complex Table with “kable” and Pipe Syntax (1.4.0) [Computer software]. [https://cran.r-project.org/web/packages/kableExtra/index.html](https://cran.r-project.org/web/packages/kableExtra/index.html)



***
> I tried including the previous notebooks in this one but the child command included the entire outside of the collapsable section. So I just saved important plots and tables from the first two assignments and included those instead.

> To make sure the objects ran fine, I loaded them in from my directory. I will upload them to the repo as well. 

