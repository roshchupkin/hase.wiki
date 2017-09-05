**HASE** was developed as a framework for cross-investigations between several high-throughput technologies (genomics, metabolomics, proteomics, high-dimensional phenotypes etc.). 
One of most popular usages of HASE is for genome-wide association studies (**GWAS**). 
Therefore we provide a dedicated tool to convert genetic data to the required format, which allows easy for manipulation and analysis of the data. For advanced python users, we show [several examples](https://github.com/roshchupkin/hase/wiki/Converting-Data#how-to-use-converted-data), how you can use the converted data outside the HASE framework.
 
Currently, HASE is able to convert PLINK, MINIMAC, VCF data formats.  

We compared HDF5 HASE format with two most popular formats for storing genetic data bed and bgen. Keeping the number of variants fixed at 2.172.718 we changed the number of subjects. 
![HDF5 HASE format versus bed and bgen ](https://www.dropbox.com/s/2t596p9e2ejtw2s/disk_space_line.png?raw=1) 

**PLEASE REMOVE SEX CHROMOSOME FROM FOLDER BEFORE TO START CONVERTING, HASE DOES NOT WORK WITH IT**

## PLINK
To convert `plink` data you need run HASE with the following parameters:  

```
python hase.py \
-mode converting \
-g /${path to folder with plink bed/bim/fam files}/ \ # this folder should contain only plink genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy # the name for your study 
```
HASE will create **three** new folders in your output directory: genotype; probes; individuals. The conversion could take some time (HASE prints info on how long it takes). After this step, you can use your output folder as genotype folder for `GWAS` [analysis](https://github.com/roshchupkin/hase/wiki/HD-GWAS).

* **genotype** folder: contains data from `.bim` files, split by chunks of variants (the size of chunk defined in config file, as `CONVERTER_SPLIT_SIZE`), for example every file contains 25000 variants for every person.   
* **individuals** folder: contains individuals id from `.bem` file 
* **probes** folder: contains variants info from `.fam` file: 'CHR', 'ID', 'distance', 'bp', 'allele1', 'allele2'. 
    
## MINIMAC 

Genotype folder should contain archived **dose** and **info** files in format: `{chunk name}.dose.gz` or `{chunk name}.info.gz`. To convert `MINIMAC` data you need run HASE with the following parameters:  

```
python hase.py \
-mode converting \
-g /${path to folder with MINIMAC dose and info files}/ \ # this folder should contain only genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy # the name for your study 
```
HASE will create **three** new folders in your output directory: genotype; probes; individuals; id_genotype. The conversion could take some time (HASE prints info on how long it takes). After this step, you can use your output folder as genotype folder for `GWAS` [analysis](https://github.com/roshchupkin/hase/wiki/HD-GWAS).

* **genotype** folder: contains data from `dose` files, split by chunks of variants (the size of chunk defined in config file, as `CONVERTER_SPLIT_SIZE`), for example every file contains 25000 variants for every person.   
* **individuals** folder: contains individuals id from `.dose` files 
* **probes** folder: contains variants info from `.info` files: 'ID' 'allele1', 'allele2', 'MAF', 'Rsq'.


There is additional option with minimac data, is possible first to create for every person separate genotype file, which could be used for your own experiments, for example to constract genetic relationship matrix (**GRM**) between pairs of individuals. 

```
python hase.py \
-mode converting \
-g /${path to folder with MINIMAC dose and info files}/ \ # this folder should contain only genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy \ # the name for your study 
-id True 
```

In this case HASE will create one more folder:
* **id_genotype** folder: contains one separate file per individual id with all genotype data from dose files.
  
### Convert minimac on cluster

Converting minimac data could take quite some time (especially with id flag), therefore if you have cluster environment Sun Grid Engine (**SGE**) you can speed-up this step and submit your jobs to cluster: 
 
```
python hase.py \
-mode converting \
-g /${path to folder with MINIMAC dose and info files}/ \ # this folder should contain only genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy \# the name for your study 
-cluster "y" 
```

## VCF

Genotype folder should contain only VCF files. To convert `VCF` data you need run HASE with the following parameters:  

```
python hase.py \
-mode converting \
-g /${path to folder with VCF files}/ \ # this folder should contain only genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy \ # the name for your study 
-vcf \# flag to show that hase has to convert VCF files
```
HASE will create **three** new folders in your output directory: genotype; probes; individuals. The conversion could take some time (HASE prints info on how long it takes). After this step, you can use your output folder as genotype folder for `GWAS` [analysis](https://github.com/roshchupkin/hase/wiki/HD-GWAS).

* **genotype** folder: contains data from `VCF` files, split by chunks of variants (the size of chunk defined in config file, as `CONVERTER_SPLIT_SIZE`), for example every file contains 25000 variants for every person.   
* **individuals** folder: contains individuals id from `.dose` files 
* **probes** folder: contains variants info : CHROM,  POS, ID, REF, ALT, QUAL, FILTER, INFO.

### Convert VCF on cluster

Converting VCF data could take quite some time, therefore if you have cluster environment Sun Grid Engine (**SGE**) you can speed-up this step and submit your jobs to cluster: 
 
```
python hase.py \
-mode converting \
-g /${path to folder with VCF files}/ \ # this folder should contain only genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy \# the name for your study 
-vcf \
-cluster "y" 
```

## How to use converted data 