## R-code

A single function, _**mlrBCsubFun**_, must be called to perform BC _intrinsic_ subtyping according to user proper choices. The function indeed requires as parameter the path of a csv dataset, including at least one sample and having the samples in each row and all the profiled genes or other data on the columns (the columns must include at least the genes of the signature of interest). Additionally, the user must provide choices concerning the sample/s to be processed, their normalization (RSEM or FPKM) and the gene signature to be used (limma50 or limma50_BWE). Eventually, the code processes one or all the samples based on the parameters set by the user, and provides as outcome the _intrisic_ subtype or an ordered list of _intrisic_ subtypes associated with the sample/s under examination. Here below the signature of the mlrBCsubFun function is reported together with a brief explanation of the needed parameters.

`mlrBCsubFun(path_parameter, chosen_sample_parameter, normalization_parameter, bwe_parameter)`

**path_parameter**: the path of the RNA-seq gene expression dataset of interest, in csv format, having samples in rows and genes in columns. At least limma50 or limma50_BWE genes must be present. ID column or other data/metadata columns are allowed. Notably, for GATA.AS1 dot format is mandatory (GATA-AS1 is not accepted).

**chosen_sample_parameter**: The row number of the sample to be processed or 0 to process all the samples in the table.

**normalization_parameter**: 0 for RSEM, 1 for FPKM

**bwe_parameter**: FALSE for limma50, TRUE for limma50_BWE

An easy example of use is provided in _intrinsic_subtyping_rmLR.R_.