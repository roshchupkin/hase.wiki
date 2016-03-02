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

	Now HASE can use only converted data. I need to do this only ones for your genotype data. HASE support PLINK and MINICAM genotype data for converting. Follow the instruction [here](https://github.com/roshchupkin/hase/wiki/Converting-Data) to convert your data.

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
