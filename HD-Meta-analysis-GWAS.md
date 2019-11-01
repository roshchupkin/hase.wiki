High-dimensional Meta analysis approach based on two methods:

*  [Partial derivatives](http://biorxiv.org/content/early/2016/02/07/038893)

* [Encoding data method from HASE framework](http://biorxiv.org/content/early/2016/01/21/037382)

Below you can find the protocol, which we propose for usage for **every consortia**, which wants to use **HASE** for high or low dimensional meta-analysis.  
***

**Before running the analysis, please, make sure that you are using the most recent HASE version. Type in your HASE directory: git pull**
***
### Create mapper files

To solve the issues with variants name and flipped alleles, which could arise during meta-analysis, we propose to use reference panel, which based on 1000 genome, and create `mapper` files. More details about mapper [here](https://github.com/roshchupkin/hase/wiki/FAQ). 

First you need to [download](https://github.com/roshchupkin/hase/blob/master/data/reference_file_link.txt) reference panel from dropbox and save it in `/HASE folder/data/`

If you don't want to use our reference panel you are free to make your own. Check the [FAQ](https://github.com/roshchupkin/hase/wiki/FAQ) how to do this. 

After you have reference panel in `data` folder, type the following command in HASE folder :

```
python ./tools/mapper.py \
-g ${path to converted genotype folder} \ 
-study_name ${name you used when converted genotype data} \
-o ${path to folder where do you want to save results mapper files} \

```
Running this script could take some time. The default parameters were set to optimize it on standard computer, but if you have cluster facilities or more RAM, you can use additional parameter `-chunk`. This parameter sets how many variants from your genotype data you want to compare with refenrece panel at once. Set it to 35.000.000 to run everything in one iteration (you need around 15Gb RAM for this).

There are two additional parameters about summary information. If you want to save information about mismatched SNPs, add `-mismatch_table`, it will save csv table in your save result folder. If you want to save information about flipped SNPs, add `-flipped_table`. 
 
This script will print summary about overlapping your genotype data with reference panel and create three files: 
* `flip_{reference panel name}_{study name}.npy` - info about flipped alleles 
* `keys_{reference panel name}_{study name}.npy` - reference variants names 
* `values_{reference panel name}_{study name}.npy` -info for HASE about missed variants and order  

### Encoding Data
In case, if you would like to perform high-dimensional GWAS analysis (more than 100 phenotypes) it is not possible to share summary statistic or `partial derivatives` due to files size. Therefore we propose encode method (HD partial derivatives) to reduce file size and do not exchange private data. More details in [HASE](http://biorxiv.org/content/early/2016/01/21/037382). 

We assume that you already [converted](https://github.com/roshchupkin/hase/wiki/Converting-Data) your genotype data and your phenotype data saved in [supported format](https://github.com/roshchupkin/hase/wiki/FAQ#data-format).

To encode data, type the following command in HASE folder :

```
python hase.py \
-g ${path to converted genotype folder} \
-study_name ${name you used when converted genotype data} \
-o ${path to folder where do you want to save results} \
-mapper ${path to mapper files folder} \
-ph ${path to phenotype folder} \
-mode encoding
```
HASE will create two directories: `encode_genotype`, `encode_phenotype`, `encode_individuals`. Additionally in output folder it will save two numpy files `F.npy` and `F_inv.npy` - matrix, which were used to encode data. 



### Single Site analysis

Single site analysis means computing only partial derivatives for sharing with central site, therefore significantly reduces computational time. 

Type the following command in HASE folder:

**Notice! That you should use real phenotype and genotype for this step!**
```
python hase.py \
-g ${path to converted genotype folder} \
-study_name ${name you used when converted genotype data} \
-ph ${path to phenotype folder} \
-cov ${path to covariates folder} \
-mapper ${path to mapper files folder} \
-o ${path to folder where do you want to save partial derivatives results} \
-mode single-meta
```

If you run not high-dimensional GWAS and did not encoded you data, then you need to add `-pd_full True` parameter. 

HASE will create several numpy files in output folder. These files contain partial derivatives, which single site need to share with central site. 

**Need to share with central site**: 

* all files from partial derivatives folder
* in case of HD GWAS, files from `encode_genotype`, `encode_phenotype` and files from `probes`, `encode_individuals` folder from converted genotype data. 
* all mapper files

**All these files do not contain private information and can not be used to extract individual level data.**  

### Meta Stage analysis

To perform final stage of meta-analysis, central site need first to collect all sharing data from single sites. 

##### Prepare data

In case of HD GWAS you need to create separate folder for every study for encoded genotype data. In such folder you should create three directories: `genotype`, `probes`, `individuals` and copy there data shared from single site. In `genotype` folder you should copy encoded genotype files. 


##### Run analysis
For not HD GWAS type the following command in HASE folder :

```
python hase.py \
-study_name ${name genotype #1} ${name genotype #2} ... \
-derivatives ${path to covariates folder #1} ${path to covariates folder #2} ... \
-mapper ${path to mapper files folder} \
-o ${path to folder where do you want to save results} \
-th ${t-stat threshold} \ 
-mode meta-stage
```

For HD GWAS type the following command in HASE folder :

```
python hase.py \
-g ${path genotype folder #1}  ${path genotype folder #2} ... \
-study_name ${name genotype #1} ${name genotype #2} ... \
-ph ${path to phenotype folder #1} ${path to phenotype folder #2} ... \
-derivatives ${path to covariates folder #1} ${path to covariates folder #2} ... \
-mapper ${path to mapper files folder} \
-o ${path to folder where do you want to save results} \
-th ${t-stat threshold} \ 
-mode meta-stage
```

##### Run analysis on cluster 

You can split analysis and run different chunks of genotype variants in parallel. You have to define how many jobs/slots you want to use on your cluster, and then submit every job separately. For example, you decided to use 100 jobs. Then you can run every job as following: 
```
python hase.py \
-g ${path genotype folder #1}  ${path genotype folder #2} ... \
-study_name ${name genotype #1} ${name genotype #2} ... \
-ph ${path to phenotype folder #1} ${path to phenotype folder #2} ... \
-derivatives ${path to covariates folder #1} ${path to covariates folder #2} ... \
-mapper ${path to mapper files folder} \
-o ${path to folder where do you want to save results} \
-th ${t-stat threshold} \ 
-mode meta-stage \
-node 100 $N \ # where N is number of current job, and 100 is total number of jobs. 
-cluster "y"
```  


### Analysis of results

For analysis of results you can run `analyser` tool, from `./tools` folder:

```
python ./tools/analyzer.py \ 
-r ${path to HASE output folder} \
-o ${path to save results.csv table} \ # make sure that this folder exist
-df ${degree of freedom of your study df=(number of individuals - number of covariates -1)}
```

This script will create `results.csv` table with following columns: 'RSID','BETA', 'p_value','t-stat', 'SE', 'phenotype'. 
