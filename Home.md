# Welcome to the **mLR_BC_Intrinsic_subtyping** wiki!

The R-code we provide allows to use our regularized multiclass Logistic Regression models, previously trained for the _Intrinsic_ subtyping of breast cancer (BC) samples, i.e. to assign a BC sample to one of the five prognosis-related breast cancer _intrinsic_ subtypes (_Luminal A, Luminal B, Basal, Her2-enriched, or Normal-like_).


## Regularized multiclass Logistic Regression classifiers
### Web services
Four REST web services are in charge of providing the intrinsic subtype of a breast cancer (BC) RNA-seq profile under evaluation. Each service is a classification process performed by a different L1-L2-regularized multiclass logistic regression, trained to work on a specific gene signature of interest and to assign one of the five breast cancer intrinsic subtypes given the corresponding gene expression data of the RNA-seq profile under study. For each supplied classifier, we set up and deployed in Azure Machine Learning Studio (https://studio.azureml.net/) a corresponding Classic Machine Learning web service, with its own default endpoint, that is its unique URL with an authorization key. The code here provided uses RCurl (https://cran.r-project.org/package=RCurl), rjson (https://cran.r-project.org/package=rjson) and sjmisc (https://cran.r-project.org/package=sjmisc) libraries to make the HTTP request and to process suitably the returned JSON response, and is authenticated to each Request-Response service with the corresponding API authorization key.

### Required genes of interest and normalization procedures 
Two are the available signature/gene sets of interest: limma50 and limma50_BWE. This latter one is a subset of the former one, so genes highlighted in pink in the following picture belong also to limma50_BWE. Notice that each sample under exam must include among its gene expression data at least the genes of the signature of interest, indicated with the expected gene name, in case of aliases.

[Limma50 and Limma50_BWE Signatures](https://drive.google.com/open?id=1Apjc6q3I3ieT-Ukk1rwtFjtWq3GaYN7q)

![Genes in limma50 and limma50_BWE](https://drive.google.com/open?id=1Apjc6q3I3ieT-Ukk1rwtFjtWq3GaYN7q)

Moreover, two services are supplied for each gene signature: one is intended for RSEM RNA-seq profiles (https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-323) and the other one for FPKM RNA-seq profiles (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3146043/). In both cases, the user must pass the gene expression values of each sample under exam, pre-processed according to the required normalization procedure (RSEM or FPKM). See [How-to](https://github.com/DEIB-GECO/mLR_BC_Intrinsic_subtyping/wiki/How-to) for further details.