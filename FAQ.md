# Input Data Structure
**Q: What if my GWAS data does not contain a column that specifies the rsID of each SNP?**

**A:** We are currently developing a tool to help you. In the mean time, you can use 1000 Genomes `.bim` files to map markernames (e.g., SNP IDs of the format 'CHR:BP:A1:A2' or any other similar format) to rsIDs. We provide `.bim` files, which can be loaded into R using the `data.table::fread()` function, for 1000 Genomes Phase 3 in the `hornet/data/maps/fullMaps/1kgPhase3MapAllSNPs.txt` file.

**Q: What if my eQTL GWAS data only contains association estimates for significant eQTLs?**

**A:** This can make causal estimation using multivariable MR (MVMR) challenging. The set of IVs used in MVMR is the union set of gene-specific IV sets. If the size of each gene-specific IV set is relatively small, the union set of them may also be relatively small. We recommend using eQTL GWAS data that contain association estimates between each SNP-gene pair that are within a cis window of each other (e.g., 1Mb), even if their association is not considered statistically significant. This type of data are available from the eQTLGen Consortium (https://www.eqtlgen.org/cis-eqtls.html) or the GTEx Consortium (https://gtexportal.org/home/datasets), to name just two resources.

**Q: What if my (genome-wide) eQTL GWAS data is not separated into different files for each chromosome?**

**A:** Create a directory/folder and put all eQTL GWAS data sets in there, even if you just have one. Give this directory/folder to the `--eQTLGWAS` flag. 

**Q: Why do I need to specify if my eQTL GWAS data is from GTEx using the `--isRawGTEx` flag?**

**A:** GTEx data do not contain a column representing rsIDs, but HORNET needs rsIDs. If you tell HORNET that you are using GTEx data, it will automatically attach rsIDs. You also do not need to specify the eQTL Z-statistic, gene BP, SNP BP, or effect allele column names because HORNET already knows what their column names should be. *NOTE: If you have downloaded the GTEx data from https://gtexportal.org/home/datasets then in any way modified its contents or column names, you should set the `--isRawGTEx` flag to be 'no' or 'false'. Then you will need to specify the eQTL Z-statistic, gene BP, SNP BP, and effect allele column names.

# Setting MVMR Parameters
**Q: Why should I only perform MVMR in loci that are associated with the outcome phenotype?**

**A:** The basic MR model for a locus is $\boldsymbol\alpha=\mathbf B\boldsymbol\theta$. If a locus has no significant associations with the outcome phenotype (however you would like to define 'significant'), then there is evidence that $\boldsymbol\alpha=\boldsymbol 0$, which implies $\boldsymbol\theta=\boldsymbol 0$ and so we don't necessarily need to perform MR in these loci. Really the restriction to outcome loci is for computational and time efficiency, and the assumption of $\boldsymbol\alpha=\boldsymbol 0$ when we do not observe anything statistically 'significant' may not always be true.

**Q: How should I choose the eQTL P-value threshold used to form gene groups using the `--geneGroupPvalueThreshold` flag?**

**A:** Genes that share significant eQTLs are grouped together, where 'significant' depends on the P-value you give the `--geneGroupPvalueThreshold` flag. Smaller P-values generally lead to smaller gene groups; larger P-values generally lead to large gene groups. When P=1, all genes sharing at least one observed SNP-gene estimate in the data will be grouped. When P=0, you are effectively performing univariable MR for each available gene. We use the default P-value threshold of 5e-8 to keep gene groups from growing to be exceedingly large.

# Saving and Interpreting Results
**Q: Why didn't HORNET save any images of estimated gene regulatory networks?**

**A:** In order to create and save these images, the `--graphNetworks` flag must receive 'yes' or 'true', the `--networkR2Thres` must be set to an achievable level, and `--minMVMRIVs` must be at least 50. That is, only loci with genetic variance explained in the disease phenotype greater than what you set `--networkR2Thres` to will be considered candidates for MNet to estimate a regulatory network, and these loci must have used at least 50 IVs. The constraint of 50 IVs is to achieve stable(r) covariance estimation. Anecdotally, experience suggests that the most common reason for HORNET not to plot network graphs is that `--networkR2Thres` and is too large and `--minMVMRIVs` is too small.


