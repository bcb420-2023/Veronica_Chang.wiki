## Objective 
* Perform non-threshold-based Gene Set Enrichment Analysis (GSEA) based on our differential gene expression analysis results from Assignment 2.
* Identify important genes and pathways in each patient group using network analysis.

**Started:** 2023-04-07 | **Completed:** 2023-04-09 \
**Estimated time:** 12 hrs | **Actual time:** 18 hrs

## Procedure
* **Gene Set Enrichment Analysis**
   * We have already previously threshold over-representation analysis (ORA) in A2, using two gene sets: GM vs WM in MS patients and GM vs WM in CON patients. Here, we will perform GSEA on the same two sets of comparisons.
   * Our parameters:
      * Software: GSEA 4.3.2
      * Ranked gene list: either `deg_ms.rnk` or `deg_con.rnk`
      * Gene set library: Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt, available [here](http://download.baderlab.org/EM_Genesets/March_02_2023/Human/symbol/) from the Bader Lab at the University of Toronto.
      * Analysis type: GSEA Preranked
      * Number of permutations: 1000
      * Max size: 200
      * Min size: 15
* **Network analysis**
   * We attempted to run EnrichmentMap from within R but ran into issues. 
   * Instead, we used the EnrichmentMap app in the [Cytoscape 3.9.1](https://cytoscape.org/) software which needed to be installed separately.
   * The default parameters were used and the edge cutoff was set to 0.375 with the Jaqcard + Overlap combined metric.

## Results
**Gene Set Enrichment Analysis**

For `MS` patients:

<img src = "https://user-images.githubusercontent.com/68797712/230780934-ef22a2d0-7482-4cfe-ace9-fd88ce445e45.png" width = "50%">

<img src = "https://user-images.githubusercontent.com/68797712/230780970-b4539458-775d-418b-a1c9-b51705bf4d3d.png" width = "50%">

For `CON` patients:

<img src = "https://user-images.githubusercontent.com/68797712/230780994-6c164004-0622-45d7-834d-f00d5ee4d235.png" width = "50%">

<img src = "https://user-images.githubusercontent.com/68797712/230780995-24716c03-7429-4852-9447-b851492f6980.png" width = "50%">


**Network analysis**

Before manual layout:

<img src = "https://user-images.githubusercontent.com/68797712/230781590-24535c54-b903-41df-bab7-aea8cc719e00.png" width = "85%">

<img src = "https://user-images.githubusercontent.com/68797712/230781595-37ac7dd0-0748-47e2-8ad9-50533312e47b.png" width = "85%">


After collapsing and using CoSE cluster layout:

<img src = "https://user-images.githubusercontent.com/68797712/230785068-846036b4-6b3c-4c73-9186-ffbe3fac773c.png" width = "85%">

<img src = "https://user-images.githubusercontent.com/68797712/230785070-e1a3ff28-718e-4f86-b6ef-e74860f2e300.png" width = "85%">


After removing irrelevant nodes/edges:

<img src = "https://user-images.githubusercontent.com/68797712/230785026-c20d8b31-7b46-4b4c-811a-72a088fa90fe.png" width = "85%">

<img src = "https://user-images.githubusercontent.com/68797712/230785023-f18db94f-eae5-4375-a258-420a22a4722c.png" width = "85%">


## Conclusions
* Publication ready annotated network included in the assignment notebook:
<img src = "https://user-images.githubusercontent.com/68797712/230787436-b2fe5fef-ff6f-4101-b120-f5e6b6a1e1ff.png" width = "65%">

* There is a lot of overlap between the MS and the CON patients - we can see that the top 5 enriched gene sets we generated with non-threshold GSEA were the same between the downregulated genes in GM vs WM of MS patients and the upregulated genes in GM vs WM of CON patients. 
* As we did in A2, we found a significant gene set, `Hallmark tnfa signaling via nfkb`. 
   * In A2, we found similar results with ORA and found that the NF-kB pathway is essential in the pathology of MS. 
   * This is also highlighted in the original paper where there was higher expression of genes in the NF-kB pathway that were found in the WM in both MS and CON patient groups.
* Many of the gene sets were no longer enriched in the MS group as seen in the publication ready annotated network. But the CON group still shows signatures of up- and downregulated gene sets. 
   * The original paper also came to similar conclusions where the number of DE genes between the GM and WM were lower in the MS group than the CON group.
   * Together, this suggests that microglia in the MS may have lost their region-specific profile. 
* Our GSEA findings are quite consistent with our ORA results from A2. 
   * But we found more themes found in this assignment that were more relevant to the conclusions drawn in the original paper.

## References
van der Poel, M., Ulas, T., Mizee, M. R., Hsiao, C. C., Miedema, S. S. M., Adelia, Schuurman, K. G., Helder, B., Tas, S. W., Schultze, J. L., Hamann, J., & Huitinga, I. (2019). Transcriptional profiling of human microglia reveals grey-white matter heterogeneity and multiple sclerosis-associated changes. Nature communications, 10(1), 1139. https://doi.org/10.1038/s41467-019-08976-7


Zrzavy, T., Hametner, S., Wimmer, I., Butovsky, O., Weiner, H. L., & Lassmann, H. (2017). Loss of 'homeostatic' microglia and patterns of their activation in active multiple sclerosis. Brain : a journal of neurology, 140(7), 1900–1913. https://doi.org/10.1093/brain/awx113


Yeh, H., & Ikezu, T. (2019). Transcriptional and Epigenetic Regulation of Microglia in Health and Disease. Trends in molecular medicine, 25(2), 96–111. https://doi.org/10.1016/j.molmed.2018.11.004


Reimand, J., Isserlin, R., Voisin, V., Kucera, M., Tannus-Lopes, C., Rostamianfar, A., Wadi, L., Meyer, M., Wong, J., Xu, C., Merico, D., & Bader, G. D. (2019). Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nature protocols, 14(2), 482–517. https://doi.org/10.1038/s41596-018-0103-9
