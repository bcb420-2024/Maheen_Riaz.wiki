I downloaded the GSEA application on Mac. 

A GSEA preranked analysis is performed on g:Profiler using the following parameters :


* [mesenchymal vs immuno rank fileLinks to an external site.](https://github.com/bcb420 2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* genesets from the [baderlab genesetLinks to an external site.](https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/)- Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024.gmt
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation - set to 2000

**Interpretation**

1. Explain the reasons for using each of the above parameters.
  - Ranked lists help identify pathways related to gene sets
  - Gene sets contains annotations
  - Maximum and minimum values help control for simpler analysis results 
  - Increasing the amount of times genesets were randomized to create a null distribution when calculating the FDR. 


2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

   1. What is its pvalue, ES, NES and FDR associated with it.
       - p <0.01 and p<0.05
       - FDR < 0.025
       - ES: 0.8653797
       - NES: 2.578585

   2. How many genes in its leading edge?
       - 3465

   3. What is the top gene associated with this geneset.
       - FBN1



> References

> Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. _Proceedings of the National Academy of Sciences_, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102




