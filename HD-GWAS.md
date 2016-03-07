## GWAS analysis 

Before run **GWAS** analysis you have to check, that you [converted](https://github.com/roshchupkin/hase/wiki/Converting-Data) your genotype data and all your data saved in right [format](https://github.com/roshchupkin/hase/wiki/FAQ#data-format).

To run analysis type the following command in HASE folder :

```
python hase.py \
-g ${path to converted genotype folder} \
-study_name ${name you used when converted genotype data} \
-o ${path to folder where do you want to save results} \
-ph ${path to phenotype folder} \
-cov ${path to covariates folder} \
-th ${t-stat threshold} \
-mode regression 
```
## Run GWAS on cluster 

You can split analysis and run different chunks of genotype variants in parallel. You have to define how many jobs/slots you want to use on your cluster, and then submit every job separately. For example, you decided to use 100 jobs. Then you can run every job as following: 
```
python hase.py \
-g ${path to converted genotype folder} \
-study_name ${name you used when converted genotype data} \
-o ${output, path to folder where do you want to save results} \
-ph ${path to phenotype folder} \
-cov ${path to covariates folder} \
-th ${t-stat threshold} \
-mode regression \ 
-node 100 $N \ # where N is number of current job, and 100 is total number of jobs. 
-cluster "y"
```  


## Analysis of results

For analysis of results you can run `analyser` tool, from `./tools` folder:

```
python ./tools/analyser.py \ 
-r ${path to HASE output folder} \
-o ${path to save results.csv table} \ # make sure that this folder exist
-df ${degree of freedom of your study df=(number of individuals - number of covariates -1)}
```

This script will create `results.csv` table with following columns: 'RSID', 'p_value','t-stat', 'SE', 'phenotype'. 