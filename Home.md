Welcome to the **BiERapp** wiki!

**BiERapp** is an interactive web application for assisting in gene prioritization in whole exome sequencing (WES) experiments. **BiERapp** uploads standard VCF formats and provides different filtering options for the variants based on known population frequencies, predicted pathologic effect, consequence types, etc. Its most interesting feature is an intuitive filter that allows reproducing any familiar pedigree with any inheritance model (including incomplete penetrance) and facilitates the selection of variants (and genes with deleterious variants) segregating along the family. Also case-control or sporadic _de novo_ mutational diseases can be analysed in this framework. **BiERapp** also manages efficiently missing values.

**BiERapp** is an open source tool based on HTML5 and javascript. The application has been developed in javascript with the Ext JS framework. The Front-end has been developed using the Bootstrap framework. BIERapp uses a fast and optimized indexing and annotating system based in Sqlite for queries. All the filtering operations are carried out locally, in the user’s browser. The relevant information on genes, variants, features, etc. used for the prioritization is remotely stored (and keep updated) in [CellBase](http://wiki.opencb.org/projects/cloud/doku.php?id=cellbase:overview) and is provided through highly efficient web services. 

BierApp is implemented using 

## Goals
BierApp has been designed with these goals in mind:

* 100% web-based using open standards such as HTML5 and SVG. No plugins or other technologies such as Flash or Java Applets are needed

## Why BierApp

## Tutorial
In the [Tutorial](wiki/tutorial) you will learn how to use BierApp web application. Tutorial covers main functionality such as:
* creating an account
* user interface functionality
* ...
