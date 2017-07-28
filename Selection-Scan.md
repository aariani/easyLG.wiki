In this panel you will be able to perform selection scans based on population structure (performed in the [Population Structure step](https://github.com/aariani/easyLG/wiki/Population-Structure)) for identifying selection sweeps, or to perform association analysis with bioclimatic data or PCA results extracted in the [Bioclimatic Data step](https://github.com/aariani/easyLG/wiki/Bioclimatic-Data)

You can choose between two sub-panels named Population Differentiation and Association Analysis.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-15%2015-55-00.png)

These two steps are independent from each other.


## Population Differentiation

This panel is mostly automatic. You need to first perform the population clustering step before this analysis. Then you need just to select the number of K (i.e. populations) for the population differentiation analysis and press the Start button. If you change the number of populations you will need to click again the Start analysis button.

After launching the analysis in the main panel you will see a histogram distribution of P values in the upper part, with a manhattan plot in the lower part of the app

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-15%2017-03-31.png)

In the lower part of the lateral panel you can select the method of P values correction. Then by clicking on the Export Results button the P values of significance for each SNPs will be downloaded into the Population_differentiation folder, along with the histogram of P values distribution and Manhattan plot.

## Association analysis

In this panel you will be able to create phenotypes files from the bioclimatic data, or the PCA on them, for using in an association analysis using the [LFMM](http://membres-timc.imag.fr/Olivier.Francois/lfmm/index.htm) of the [LEA package](http://membres-timc.imag.fr/Olivier.Francois/LEA/index.htm). This sub-panel is divided into two steps

### Phenotypes file creation
In the first step you will need to select the phenotype file (bioclimatic of PCA data) to convert into the env format necessary for LFMM.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-07-20%2016-17-52.png)

After selecting the phenotype file a new folder named Association_analysis will be created with the env files (one file for each of the phenotype file columns. After performing this step you can proceed with the association analysis

### Association analysis
In this step you will perform an association analysis for identifying SNPs significantly association with bioclimatic variables or principal component. In the lateral panel you will have to select one of the variable file create in the [phenotypes file creation step](#phenotypes-file-creation). Before starting the analysis you will have also to select also the number of population K for the analysis (based on the [Population Structure step](https://github.com/aariani/easyLG/wiki/Population-Structure)), the number of repetitions for each association, and click on the missing data icon if your SNPs dataset contain missing data. 

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-07-20%2016-20-01.png)

By clicking the Run association analysis button you will launch the association for the env file selected. When finished you will see a histogram distribution of P values in the upper part, with a manhattan plot in the lower part of the app

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-15%2017-35-08.png)

In the lower part of the lateral panel you can select the method of P values correction. Then by clicking on the Export Results button the P values of significance for each SNPs will be downloaded into the Association_analysis folder, along with the histogram of P values distribution and Manhattan plot.

**You can perform this step multiple times for different bioclimatic variables/principal components.**

Continue to the [next step](https://github.com/aariani/easyLG/wiki/Annotation)



