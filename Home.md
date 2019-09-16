# Welcome to the **mLR_BC_Intrinsic_subtyping** wiki!

The R-code we provide allows to use our regularized multiclass Logistic Regression models, previously trained for the _Intrinsic_ subtyping of breast cancer (BC) samples, i.e. to assign a BC sample to one of the five prognosis-related breast cancer _intrinsic_ subtypes (_Luminal A, Luminal B, Basal, Her2-enriched, or Normal-like_).


## Regularized multiclass Logistic Regression classifiers
### Web services
Four REST web services are in charge of providing the intrinsic subtype of a breast cancer (BC) RNA-seq profile under evaluation. Each service is a classification process performed by a different L1-L2-regularized multiclass logistic regression, trained to work on a specific gene signature of interest and to assign one of the five breast cancer intrinsic subtypes given the corresponding gene expression data of the RNA-seq profile under study. For each supplied classifier, we set up and deployed in Azure Machine Learning Studio (https://studio.azureml.net/) a corresponding Classic Machine Learning web service, with its own default endpoint, that is its unique URL with an authorization key. The code here provided uses RCurl (https://cran.r-project.org/package=RCurl), rjson (https://cran.r-project.org/package=rjson) and sjmisc (https://cran.r-project.org/package=sjmisc) libraries to make the HTTP request and to process suitably the returned JSON response, and is authenticated to each Request-Response service with the corresponding API authorization key.

### Required genes of interest and normalization procedures 
Two are the available signature/gene sets of interest: limma50 and limma50_BWE. This latter one is a subset of the former one, so genes highlighted in pink in the following picture belong also to limma50_BWE. Notice that each sample under exam must include among its gene expression data at least the genes of the signature of interest, indicated with the expected gene name, in case of aliases.

![PROVA](https://www.google.com/imgres?imgurl=https%3A%2F%2Fwww.ideefesta.it%2Fassets%2Fimages%2Ftest%2Ftest-intelligenza-sociale.jpg&imgrefurl=https%3A%2F%2Fwww.ideefesta.it%2Ftest%2Ftest-intelligenza-sociale.html&docid=n5kl-Grel69GEM&tbnid=r-Gnq1QiqZn08M%3A&vet=10ahUKEwjPxZSggtXkAhXfD2MBHYbjBJoQMwhOKAUwBQ..i&w=430&h=323&bih=722&biw=1536&q=TEST&ved=0ahUKEwjPxZSggtXkAhXfD2MBHYbjBJoQMwhOKAUwBQ&iact=mrc&uact=8)

Moreover, two services are supplied for each gene signature: one is intended for RSEM RNA-seq profiles (https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-323) and the other one for FPKM RNA-seq profiles (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3146043/). In both cases, the user must pass the gene expression values of each sample under exam, pre-processed according to the required normalization procedure (RSEM or FPKM).



A single function, _mlrBCsubFun_, must be called to perform BC _intrinsic_ subtyping according to user proper choices. The function indeed requires as parameter the path of a csv dataset, including at least one sample and having the samples in each row and all the profiled genes or other data on the columns (the columns must include at least the genes of the signature of interest). Additionally, the user must provide choices concerning the sample/s to be processed, their normalization (RSEM or FPKM) and the gene signature to be used (limma50 or limma50_BWE). Eventually, the code processes one or all the samples based on the parameters set by the user, and provides as outcome the _intrisic_ subtype or an ordered list of _intrisic_ subtypes associated with the sample/s under examination. Here below the signature of the mlrBCsubFun function is reported together with a brief explanation of the needed parameters.

**_mlrBCsubFun_(path_parameter, chosen_sample_parameter, normalization_parameter, bwe_parameter)**

**path_parameter**: the path of the RNA-seq gene expression dataset of interest, in csv format, having samples in rows and genes in columns. At least limma50 or limma50_BWE genes must be present. ID column or other data/metadata columns are allowed. Notably, for GATA.AS1 dot format is mandatory (GATA-AS1 is not accepted).

**chosen_sample_parameter**: The row number of the sample to be processed or 0 to process all the samples in the table.

**normalization_parameter**: 0 for RSEM, 1 for FPKM

**bwe_parameter**: FALSE for limma50, TRUE for limma50_BWE

An easy example of use is provided in _intrinsic_subtyping_rmLR.R_.