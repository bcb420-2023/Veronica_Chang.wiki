## Objective 
* Perform non-threshold-based Gene Set Enrichment Analysis (GSEA) based on our differential gene expression analysis results from Assignment 2.
* Identify important genes and pathways in each patient group using network analysis.

**Started:** 2023-04-07 | **Completed:** 2023-04-XX \
**Estimated time:** 12 hrs | **Actual time:** XX hrs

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


## Conclusion
* Publication ready annotated network
<img src = "https://user-images.githubusercontent.com/68797712/230787436-b2fe5fef-ff6f-4101-b120-f5e6b6a1e1ff.png" width = "65%">



## References
