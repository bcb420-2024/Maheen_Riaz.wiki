Run a [g:profiler ](https://biit.cs.ut.ee/gprofiler/gost)enrichment analysis with the following parameters using [gene list](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt):

##### Data sources : Reactome (REAC), Go biologoical process (GO:BP), and Wiki pathways (WP)

##### Multiple hypothesis testing - Benjamini hochberg


##### Discussion

* What is the top term returned in each data source?

   * GO:BP - immune system process
   * REAC - Immune System
   * WP - TYROBP causal network in microglia

* How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

   * GO:BP - immune system process: 2103
   * REAC - Immune System: 2052
   * WP - TYROBP causal network in microglia: 60


* How many genes from our query are found in the above genesets?
   * GO:BP - immune system process: 256
   * REAC - Immune System: 218
   * WP - TYROBP causal network in microglia: 27

* Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
  
   Yes, the results changed for: 
   * GO:BP - regulation of leukocyte proliferation: 190 (total genes) & 48(genes from our query are found in the genesets)
   * REAC - Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell: 181 & 46

   The results remained the same for:
   * WP - TYROBP causal network in microglia: 60 & 27


* Which of the 4 ovarian cancer expression subtypes do you think this list represents?
  * This list represents High-grade serous ovarian carcinoma (HGSOC) because the terms are related to immune system and its pathways (Khashaba et al., 2022). 

* Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
  * If the size is limited to between 5 and 200 genes TFEC is not found annotated in any of the sources. When expanding the size to be between  3 to 10000 genes resulted in the following: 
    * GO:BP - response to stimulus
    * GO:BP - response to stress
    * GO:BP - cellular response to stimulus
    * GO:BP - positive regulation of biological processes




> Khashaba, M., Fawzy, M., Abdel-Aziz, A., Eladawei, G., & Nagib, R. (2022). Subtyping of high grade serous ovarian carcinoma: 
      Histopathological and immunohistochemical approach. Journal of the Egyptian National Cancer Institute, 34(1), 6. 
      https://doi.org/10.1186/s43046-022-00104-9

