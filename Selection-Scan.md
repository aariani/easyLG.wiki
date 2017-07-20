In this panel you will be able to perform selection scans based on population structure (performed in the [Population Structure step](https://github.com/aariani/easyLG/wiki/Population-Structure) for identifying selection sweeps, or to perform association analysis with bioclimatic data or PCA results extracted in the [Bioclimatic Data step](https://github.com/aariani/easyLG/wiki/Bioclimatic-Data)

You can choose between two sub-panels named Population Differentiation and Association Analysis.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-15%2015-55-00.png)

These two steps are independent from each other.


## Population Differentiation

This panel is mostly automatic. You need to first perform the population clustering step before this analysis. Then you need just to select the number of K (i.e. populations) for the population differentiation analysis and press the Start button. If you change the number of populations you will need to click again the Start analysis button.

After launching the analysis in the main panel you will see a histogram distribution of P values in the upper part, with a manhattan plot in the lower part of the app

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-15%2017-03-31.png)

In the lower part of the lateral panel you can select the method of P values correction. Then by clicking on the Export Results button the P values of significance for each SNPs will be downloaded into the Population_differentiation folder.

## Association analysis

In this panel you will be able to create phenotypes files from the bioclimatic data, or the PCA on them, for using in an association analysis using LFMM.

### Phenotypes file creation


