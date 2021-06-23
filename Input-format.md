# Base data
For RapidoPGS, PRS-CS and PRSice, provide the GWAS summary statistics data containing the genotype-phenotype associations as base file. For PLINK, provide the file containing the posterior SNP effect sizes as base file. Preferably, the base file should be .gz compressed, but plain text should also work. The file should be tab-delimited and the header should consist of a single line. The table below describes the configuration file parameters required for each method. `R` and `O` indicate that an parameter is 'required or 'optional', respectively. 

Parameter|Description|RapidoPGS|PRS-CS|PRSice|PLINK
---|---|---|---|---|---
`BASEDATA`|Path to the file containing the base data|R|R|R|R
`BF_BUILD`|Build of the base file, e.g. "hg19" or "hg38"|R|||
`BF_ID_COL`|Name of the SNP ID column in the base file|R|R|R|R
`BF_CHR_COL`|Name of the chromosome column in the base file|R||R|
`BF_POS_COL`|Name of the position column in the base file|R||R|
`BF_EFFECT_COL`|Name of the effect allele column in the base file|R|R|R|R
`BF_NON_EFFECT_COL`|Name of the non-effect allele column in the base file|R|R|R|
`BF_STAT`|Type of measure in the BF_STAT_COL, either "beta" or "or"|*|R|R|
`BF_STAT_COL`|Name of the beta/OR/effect size column in the base file|R|R|R|R
`BF_FRQ_COL`|Name of the effect allele frequency column in the base file|R/O**|||
`BF_SE_COL`|Name of the column of the standard error of the beta/OR value|R|||
`BF_PVALUE_COL`|Name of the column containing the P-values of the assocation test|R|R|R|
`BF_SBJ_COL`|Name of the column containing the sample size for each variant|R/O***|||
`BF_SAMPLE_SIZE`|Sample size of the GWAS|R/O***|R||
`BF_TARGET_TYPE`|"cc" for a case control trait, "quant" for a quantative trait|R|||

\* RapidoPGS might or might not support odds ratios.\
** Required for Rapido for quantative traits only.\
*** For quantative traits using Rapido, provide either `BF_SBJ_COL` or `BF_SAMPLE_SIZE`.

# Target data
The target data contains the genotypes of individuals within a population. We currently only support target data in [BGEN format](https://www.well.ox.ac.uk/~gav/bgen_format/) v1.2. BGEN 1.1 and 1.3+ have not been tested and might work. The following configuration file parameters related to the target data are required for all methods:
* `VALIDATIONDATA` : path to the directory containing the validation data, e.g. `/hpc/data/_ae_originals`
* `VALIDATIONPREFIX` : prefix of the validation data excluding the chr-number and extension, e.g. `aegs_combo_1kGp3GoNL5_RAW_chr`
* `VAL_REF_POS` : position of the reference allele in the .BGEN file relative to the alternative allele: _ref-first_, _ref-last_ or _ref-unknown_.

# Sample file
Please provide a sample file in the [SNPTEST sample file format](https://www.well.ox.ac.uk/~gav/qctool_v2/documentation/sample_file_formats.html). 





