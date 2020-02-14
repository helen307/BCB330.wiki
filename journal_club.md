# Title
* Transcriptome sequencing of lncRNA, miRNA, mRNA and interaction network constructing in coronary heart disease. [PMID:31443660](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6708182/)
# Background
* Long noncoding and microRNA can regulate mRNA, while gene-gene interaction has not been investigated in CHD
* CVD (cardiovascular diseases)
# Goal
* Explore co-expression network of lncRNA-miRNA-mRNA, to analyze correlation between clinical parameters and key genes in the network
# Results
### 1. RNA-seq: identify DE lncRNA, miRNA, mRNA in CHD patients with UA (unstable angina) and healthy controls
* _known_: 90% lncRNA, 50% miRNA , 50% mRNA
* _DE fold change > 2.0_: 
  * 62 _lncRNA_: 5 up, 57 down
  * 332 _miRNA_: 190 up, 142 down
  * 366 _mRNA_: 190 up, 176 down
### 2. DE lncRNA, miRNA, mRNA distinctively classified the transcriptome profiles of CHD from healthy control
* _Cluster analysis & PCA_: understand different _characteristics_ between CHD and control
  1) _Hierarchical clustering_: CHD and healthy control are well _distinguished_
  2) _PCA_: distinct _expression signatures_ of all 3 RNA types between CHD and control
### 3. Immune related molecular function and biological process of DE RNAs play a role in CHD
* _GO & KEGG_: reveal the role of related DE lncRNA and miRNAs.
  * DAVID 6.7
  * _GO enrichment_: In up-regulated and down-regulated mRNA, basic cellular activity and immune response are different
  * _KEGG enrichment_: mapped DE mRNA and KEGG pathway into 1 interaction network, showed the overlap of different mRNAs in different pathways.
### 4. DE lncRNA, miRNA, mRNA formed gene-gene networks by mutual interaction
* Pearson correlation and coefficients, starBase
* 10 lncRNA, 22 down-regulated mRNA, 51 up-regulated miRNA, 129 interactions (by Cytoscape)
* By Venn Diagram, 4 pivotal genes . They 3 only interact with the mRNA
  * lncRNA: CTA-384D8.35, CTB-114C7.4
  * miRNA: miR-4497
  * mRNA: NR4A1
* 22 mRNA perform GO & KEGG enrichment analysis by DAVID: DE lncRNA and miRNA in gene-gene interaction network may involve in these functional biological process via DE mRNAs they interact with.
### 5. Correlations exist between genes in interaction network and clinical parameters
* Pearson correlation coefficients: 6 miRNA were significantly correlated to 3 clinical parameters
  * Ejection Fraction (EF): miR-326, miR-4497, miR-92a-1-5p
  * Total Cholesterol (TC): miR-3609
  * Homocysteine (Hys): miR-2904, novel-m0829-3p
### 6. qRT-PCR validated the mutual interactions between pivotal genes in interaction network
* The pivotal genes are DE in CHD compared to control
### 7. Lentivirus-induced shRNA infection validated the gene-gene interactions
* To validate: over-express 2 lncRNA, 1 miRNA in Human Umbilical Vein Endothelial Cells (HUVECs)
* Expression level of NR4A1 is up-regulated in CTB and miR-4497, but NR4A1 is down-regulated in CTA
# Final Results
* 62 lncRNA, 332 miRNA, 366 mRNA are DE
* GO & KEGG show immune related molecular mechanisms and biological processes play a role in CHD
* Gene-gene interaction network: 
  * 6 miRNA correlated to left ventricular ejection fraction, total cholesterol and homocysteine
  * 2 lncRNA, 1 miRNA, 1 mRNA -> pivotal genes
# Conclusion
* Shown the potential of lncRNA, miRNA, mRNA to be biomarkers
