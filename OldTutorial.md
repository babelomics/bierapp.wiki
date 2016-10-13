This section explains how to use [BiERapp](http://bierapp.babelomics.org/old). 

### **User interface functionality**
On the top of home page, there are two information options about BiERapp: _documentation_ and _tutorial_.  
After logging in, job names can be visualized on the right of main page and clicking each of them, it is possible to know its variant results.

![functionality](images/funcionality.png)

### **Upload**
The input is a **VCF file**: **individual VCF** file for only one sample or **multisample VCF** file for several samples (families or group of cases /controls). 

[HPG Variant] (http://www.opencb.org/subprojects/variant) includes  tools to manage VCF files:
merging several VCF files in an only multisample VCF, splitting one into several files and retrieving statistics related to variants and samples.

[More information about Variant Calling Format.](http://www.1000genomes.org/wiki/Analysis/Variant%20Call%20Format/vcf-variant-call-format-version-41)
###


### How does BiERapp work?:
   - After uploading VCF file, BiERapp detects variants for all samples.
   - Initial results show the whole set of variants. This is a general first view of detected variants. Next step for  each user is defining his own strategy of filtering according to his interests.


### Filtering options:
There are several filters to define the best strategy of variant selection. It is possible to choose one or several filtering options at the same time: 

![filters](images/allfilters.png)

 - **Region**. Several possibilities to define a region:
   - _Only one chromosomal region_: 1:1-10000000  
   - _Several regions_ (separated by comma):  1:1-10000000, 2:1-10000000  
   - _Some chromosomes_(separated by comma): 4,5,8 
 - **Gene**. Only variants for a group of genes. Example: BRCA2,PPL (separated by comma)
 - **Segregation**. This intuitive filter that allows reproducing any familiar pedigree with any inheritance model. Also case-control or sporadic de novo mutational diseases can be analysed in this framework. BiERapp also manages efficiently _missing values_ (by default BiERapp shows variants with 0 missing values for genotypes, but you can modify this parameter).   We only have to select the possible genotypes for each sample:

![samples](images/samples.png)
 - [MAF](http://en.wikipedia.org/wiki/Minor_allele_frequency). This filter is based on known population frequencies: [Exome Variant Server](http://evs.gs.washington.edu/EVS/) and [1000 Genomes](http://www.1000genomes.org/), including several subpopulations:

![filters](images/populations.png)


 - **Effect**. Selecting one or multiple [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html). By default is select _Non synonymous codon_ but it is possible uncheck or selecting several effects at the same time.




### BiERapp outputs:
   - **Summary**.
     - _Global statistics_: frequencies about number of variants, indels, snps, biallelic, multiallelic, transitions, transversions, % PASS, Ti/Tv Ratio and average quality.
     - _Graphical representation_ for different [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html). 

![summary](images/summary.png)
   - **Variants and effects**. Detected variants and its effects for all samples. 
     - _Variant information_. BiERApp shows detailed information for each variant: controls [MAF](http://en.wikipedia.org/wiki/Minor_allele_frequency), [SNP id](http://www.ncbi.nlm.nih.gov/SNP/), [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html), [SIFT](http://sift.jcvi.org/), [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html),....   
Clicking  drop down buttons, it is possible order this information for any of these variables and adding  information for new variables. 
![variant info](images/variant_info.png)
     - _Effect information_ for each variant:
![effect info](images/variant_effect.png)
   - **Genome viewer**. Selected variants can be visualized from our genome browser:

![genome viewer](images/genome_viewer.png)

### **Creating an account**

In addition to run occasional sessions you can have an account in BiERapp. It is free. Once your account is created you can log in into a private session. All the jobs you run will be saved there and will appear in the next session.

To create a new account, you only have to click **sign in**. It will appear a new window where you can select **new account** and fill in some fields:  

![registering](images/registering.png)


### **Contact**
To report an error or suggestion, please contact us at: babelomics@cipf.es