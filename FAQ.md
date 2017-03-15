# Table of Contents  
[Data format](#data-format)  

[Mapper](#mapper)

[Reference panel](#reference-panel)  

[Exclude or include variants for analysis](#exclude-or-include-variants-for-analysis)

[Missing values in phenotypes or covariates](#missing-values-in-phenotypes-or-covariates)

[Why HDF5?](#why-hdf5)

### Data format 

1. **Phenotype data**.

	* Formats: `csv, txt, npy`.

	* Table format: 

	In case of `csv/txt` tables should have headers; first column unique subjects id; columns should be separated by tabs; columns names (except first one) unique phenotype names. 

	For `npy` format, data could be saved as 2d nparray (NxM) using numpy function `np.save()`, where N-number of subjects; M-number of phenotypes. Example, `np.save('~/phenotypes/example.npy',d)`. But, it is necessary make additional file with subjects id and phenotype names information. For example, if we have only one file with phenotypes `phen.npy`:

	```python

	dic={}
	dic['id']=subject_id # list of unique id for subjects in the same order as they weresaved in phen.npy
	dic['example.npy']=phenotype_names # list of unique phenotype names in the same order as they were saved in phen.npy
	np.save('/path_to_phenotype_folder/info_dic.npy',dic) 
	```

	* Folder: in folder should be only phenotype data files. There could be as many files as you want. We recommend split you data set to several files by `<5000` phenotypes per file.

2. **Genotype data**:

	* Formats: `.h5`.

	Now HASE can use only converted data. I need to do this only ones for your genotype data. HASE support PLINK, MINICAM, VCF genotype data for converting. Follow the instruction [here](https://github.com/roshchupkin/hase/wiki/Converting-Data) to convert your data.

	* Folder: during converting HASE organize itself data into three folders: `probes`, `individuals` and `genotype`. 

3. **Covariates data**:

	* Formats: `csv, txt, npy`.

	* Table format: 

	In case of `csv/txt` tables should have headers; first column unique subjects id; columns should be separated by tabs; columns names (except first one) unique covariate names. 

	For `npy` format, data could be saved as 2d nparray (NxM) using numpy function `np.save()`, where N-number of subjects; M-number of phenotypes. Example, `np.save('~/phenotypes/example.npy',d)`. But, it is necessary make additional file with subjects id and covariate names information. For example, if we have file with covariates `covar.npy`:

	```python

	dic={}
	dic['id']=subject_id # list of unique id for subjects in the same order as they weresaved in covar.npy
	dic['example.npy']=covariate_names # list of unique phenotype names in the same order as they were saved in covar.npy
	np.save('/path_to_covariate_folder/info_dic.npy',dic) 
	```

	* Folder: in folder should be only covariate data files. Unlike phenotype folder, in covariate should be only one data file (or two, plus `info_dic.npy` if you use npy format). 

### Mapper 
#### Create mapper files

To solve the issues with variances name and flipped alleles, which could arise during meta-analysis, we propose to use reference panel, which based on 1000 genome, and create `mapper` files. 

First you need to [download](https://github.com/roshchupkin/hase/blob/master/data/reference_file_link.txt) reference panel from dropbox and save it in `/HASE folder/data/`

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
* `keys_{reference panel name}_{study name}.npy` - reference variances names 
* `values_{reference panel name}_{study name}.npy` -info for HASE about missed variances and order  

### Reference panel

The reference panel file is zip space separated table of information about variants from 1000 Genome. You can download it from [here](https://github.com/roshchupkin/hase/blob/master/data/reference_file_link.txt).
```
ID bp str_allele1 str_allele2 CHR allele1 allele2
rs58108140 10583 G A 1 9088027334 8320025024
rs189107123 10611 C G 1 8576025794 9088027334
rs180734498 13302 C T 1 8576025794 10752032341
rs144762171 13327 G C 1 9088027334 8576025794
1-13957 13957 TC T 1 10752064596096957 10752032341
rs151276478 13980 T C 1 10752032341 8576025794
rs140337953 30923 G T 1 9088027334 10752032341
1-46402 46402 C CTGT 1 8576025794 1654719638777055072
1-47190 47190 G GA 1 9088027334 9088054599082070

```
Where `str_allele1` is string representation and `allele1` is a hash of `str_allele1`. 

### Exclude or include variants for analysis

With **HASE** it is very easy to include and(or) exclude variants for analysis. First you need to download additional file from [here](https://www.dropbox.com/s/ajq6ngv1090splo/1000Gp1v3.ref_info.h5?dl=0) and save it to you `${HASE path}/data/` folder together with reference panel file. 

Then you just need to create `csv` file with list of included or excluded variants, based on ID or chr/bp:

```
CHR,bp
1,1165539
```
or 

```
ID
rs11260563
rs1868230
rs66816086
rs13130553
```
All what you need now is to run HASE with additional parameters `-snp_id_inc include.csv` and (or) `-snp_id_exc exclude.csv`. 
 
### Missing values in phenotypes or covariates.

**HASE** does not support missing values. It runs all phenotypes simultaneously,therefore if to drop ids with at least one missed value automatically, too many subjects or phenotypes could be excluded. 

Now it is up to user to decide which phenotypes/subjects to include in study. 
It depends on the situation, but, for example, if some phenotypes are missed for many subjects it is easy and faster to run these phenotypes separately for subset of subjects. So just to create new folder (for phenotypes or covariates) and put data with these phenotypes there. 

### Why HDF5? 
In our framework we integrated the most popular data format for storing fixed datasets on filesystem without using a database engine. Hierarchical Data Format [HDF](https://www.hdfgroup.org/) consists of a set of file formats (HDF4, HDF5) designed to store and organize large amounts of data. Originally developed at the [National Center for Supercomputing Applications](http://www.ncsa.illinois.edu/) and specially optimized for I/O operations. We would like to underline that HDF is not a “new” file format, but has a 25 year history of rigorous development and optimization. 

We compared HDF5 HASE format to .bed and .bgen. Keeping the number of variants fixed at 2.172.718 we changed the number of subjects. As can be seen in the Figure below, with increasing number of subjects the difference becomes more significant (2.8Gb versus 498Mb for 3000 subjects). 
![HDF5 HASE format versus bed and bgen ](https://www.dropbox.com/s/2t596p9e2ejtw2s/disk_space_line.png?raw=1) 

Importantly, there are reasons to use HDF5 that go beyond the size of storing the data. 

* The HASE framework allows for performing genome-wide association studies, but is certainly not limited to genetic data. While formats such .bed and .bgen are optimized to store allele info, HDF5 does not use any a prior knowledge about data and therefore makes it compatible for other types of omics data outside of the genetics field.

* HDF5 is supported by many commercial and non-commercial software platforms, including Java, MATLAB, Scilab, Octave, Mathematica, IDL, Python, R, and Julia. Potentially this allows users, familiar with any of these languages, to develop their own programs with fast omics data manipulation without knowledge about the data format itself. 

* Using standard data format, compared to field/data specific, has more advantages. Many data manipulation problems are common to different research fields. The python PyTables library (http://www.pytables.org), which sits over HDF5 data format, additionally to standard compression has implemented Blosc (http://blosc.org/) algorithm, which works by dividing datasets in blocks that are small enough to fit in caches of modern processors and perform decompression there, therefore speedups computational time with compressed data by avoiding the decompression in random access memory (RAM). We did not explore this option yet, but the future HASE users could have great benefits from it. 

Based on our experience with the HDF5 format we believe that it has a lot of potential for applications in the omics fields. 
