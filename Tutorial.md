BiERapp is an interactive web application for assisting in gene prioritization in whole exome sequencing (WES) experiments.

This section explains how to use  main tasks for [BiERapp](http://bierapp.babelomics.org/):
 - On the right top of home page, there are two buttons _Login_ and _Sign up_, and a help option that contains: _documentation_ and _tutorial_.

![bierapp_login](images/new/bierapp_login.png)

- After logging in, other options can be visualized on the top of main page.

![bierapp_home](images/new/bierapp_home.png)

 - To create a new account in BiERapp, you only have to click **sign in**. It will appear a new window where you can select **new account** and fill in some fields.
It is free. Once your account is created you can log in into a private session. All the jobs you run and all the panels you create will be saved there and will appear in the next session.
 - We'll see the different functionalities of the tool.

### Loading Samples
From _My Data_ or from _Study Browser_ you can:
- Create a Project
- Create a Study
- Upload Files: The input is a **VCF file**: **individual VCF** file for only one sample or **multisample VCF** file for several samples (families or group of cases /controls). 

![bierapp_upload](images/new/bierapp_upload.png)

You must click in Upload button and a new window will open. You can choose a VCF file and wait to finish the validation. If there is no errors in your file,then you can click in Upload and the VCF will load and begin automatic indexing. If there are one or more errors can not load the file, you must correct the errors shown in errors tab. If there is more than hundred errors, validation is stopped automatically. There is also a stop button and a revalidate button.

![bierapp_indexing](images/new/bierapp_indexing.png)


### How does BiERapp work?
   - After uploading VCF file, BiERapp detects variants for all samples.
   - You can select one or more samples in READY status to see them in Variant Browser.

![bierapp_variantBrowser](images/new/bierapp_variantBrowser.png)

   - Initial results show the whole set of variants. This is a general first view of detected variants. Next step for  each user is defining his own strategy of filtering according to his interests.

![bierapp_result](images/new/bierapp_result.png)

Clicking  drop down buttons, it is possible order this information for any of these variables.

### Filtering options
There are several filters to define the best strategy of variant selection. It is possible to choose one or several filtering options at the same time: 

 - **Segregation**: This intuitive filter that allows reproducing any familiar pedigree with any inheritance model. Also case-control or sporadic de novo mutational diseases can be analysed in this framework. BiERapp also manages efficiently _missing values_ (by default BiERapp shows variants with 0 missing values for genotypes, but you can modify this parameter). We only have to select the possible genotypes for each sample.

![bierapp_segregation](images/new/bierapp_segregation.png)

 - **Somatic**: You can choose Somatic or Germinal samples and search intersection.

![bierapp_somatic](images/new/bierapp_somatic.png)

 - **Position**:
+ Region: Several possibilities to define a region:
       - _Only one chromosomal region_: 1:1-10000000  
       - _Several regions_ (separated by comma):  1:1-10000000, 2:1-10000000  
       - _Some chromosomes_(separated by comma): 4,5,8 
+ Gene: Only variants for a group of genes. Example: BRCA2,PPL (separated by comma)
+ SNPId: Example: rs9988179,rs140361978 (separated by comma)

![bierapp_position](images/new/bierapp_position.png)

 - **Type**: SNV, INDEL, CNV, MNV, SV

![bierapp_type](images/new/bierapp_type.png)

 - **Population frequencies**: This filter is based on known population frequencies, including several subpopulations:
+ 1000 Genomes Phase 3: [1000 Genomes](http://www.1000genomes.org/)
+ ESP 6500: [Exome Variant Server](http://evs.gs.washington.edu/EVS/) 
+ ExAC: [Exome Aggregation Consortium] (http://exac.broadinstitute.org/)

![bierapp_freqs](images/new/bierapp_freqs.png)

 - **Protein substitution scores**:
+ [SIFT](http://sift.jcvi.org/)
+ [PolyPhen](http://genetics.bwh.harvard.edu/pph/index.html)
+ [CADD](http://cadd.gs.washington.edu/)

![bierapp_scores](images/new/bierapp_scores.png)

 - **Conservation**: Set pathogenicity thresholds.
+ PhastCons is a program for identifying evolutionarily conserved elements in a multiple alignment, given a phylogenetic tree.
+ PhyloP scores measure evolutionary conservation at individual alignment sites

![bierapp_conservation](images/new/bierapp_conservation.png)

 - **Consequence types**: Effect. Selecting one or multiple [consequence type](http://www.ensembl.org/info/genome/variation/predicted_data.html). It is possible uncheck or selecting several effects at the same time. The terms are sorted by the [IMPACT] (http://www.ensembl.org/Help/Glossary?id=535) rating of the severity of the variant consequence (high, moderate, low or modifier).

![bierapp_CT](images/new/bierapp_CT.png)

 - **Gene ontology**: [GO] (http://geneontology.org/)

![bierapp_GO](images/new/bierapp_GO.png)

 - **Human Phenotype Ontology**: [HPO] (http://human-phenotype-ontology.github.io/)

![bierapp_HPO](images/new/bierapp_HPO.png)


### Variant Data

Under the table of variants you can find more information about a selected variant.

- First tab _Overview_ shows a graph about protein substitution scores and conservation scores.

![bierapp_overview](images/new/bierapp_overview.png)

- Second tab _Genomic context_ shows the Genome Viewer. 

![bierapp_gv](images/new/bierapp_gv.png)

- Third tab _Pop.Frequencies_ shows all frequencies asociated to the selected variant, in table format and in graph format. 

![bierapp_popFreq](images/new/bierapp_popFreq.png)

- Fourth tab shows the _Effect_ information for each variant:


### **Contact**
To report an error or suggestion, please contact us at: babelomics@cipf.es

