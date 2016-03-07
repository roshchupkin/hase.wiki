**HASE** was developed as framework for cross-investigations between several high-throughput technologies (genomics, metabolomics, proteomics, high-dimensional phenotypes etc.). 
One of most popular usage of HASE is for genome-wide association studies (**GWAS**). 
Therefore we provide special tool to convert genetics data to the special format, which allows easy manipulate and perform analysis with data. For advanced python users, we showed [several examples](https://github.com/roshchupkin/hase/wiki/Converting-Data#how-to-use-converted-data), how you can use this converted data outside HASE.
 
Currently HASE is able to convert PLINK and MINICAM data formats.  

## PLINK
To convert `plink` data you need run HASE with following parameters:  

```
python hase.py \
-mode converting \
-g /${path to folder with plink bed/bim/fam files}/ \ # this folder should contain only plink genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy \ # the name for your study 
```
HASE will create **three** new folders in your output directory: genotype; probes; individuals. The converting could take some time. HASE prints info how long it takes. After this step, you can use your output folder as genotype folder for `GWAS` [analysis](https://github.com/roshchupkin/hase/wiki/HD-GWAS).

* **genotype** folder: contains data from `.bim` files, split by chunks of variants (the size of chunk defined in config file, as `CONVERTER_SPLIT_SIZE`), for example every file contains 25000 variants for every person.   
* **individuals** folder: contains individuals id from `.bem` file 
* **probes** folder: contains variants info from `.fam` file: 'CHR', 'ID', 'distance', 'bp', 'allele1', 'allele2'. 
    
## MINIMAC 

To convert `MINIMAC` data you need run HASE with following parameters:  

```
python hase.py \
-mode converting \
-g /${path to folder with MINIMAC dose and info files}/ \ # this folder should contain only genotype data 
-o /${output path empty folder where you want to save converted data}/ \
-study_name ExampleStudy \ # the name for your study 
```
HASE will create **four** new folders in your output directory: genotype; probes; individuals; id_genotype. The converting could take some time. HASE prints info how long it takes. After this step, you can use your output folder as genotype folder for `GWAS` [analysis](https://github.com/roshchupkin/hase/wiki/HD-GWAS).

* **genotype** folder: contains data from `dose` files, split by chunks of variants (the size of chunk defined in config file, as `CONVERTER_SPLIT_SIZE`), for example every file contains 25000 variants for every person.   
* **individuals** folder: contains individuals id from `.dose` files 
* **probes** folder: contains variants info from `.info` files: 'ID' 'allele1', 'allele2', 'MAF', 'Rsq'.
* **id_genotype** folder: contains one separate file per individual id with all genotype data from `dose` files. 

## How to use converted data 