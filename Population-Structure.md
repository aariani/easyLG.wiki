In this panel you will be able to perform population structure analysis using the tess3r packages.

First of all you will need to load the coordinates file, select the ploidy of your organism, the range of the number of populations and the repetitions of the sampling. The app will load automatically the genotypic data converted during the first step in the [Project Home](https://github.com/aariani/easyLG/wiki/Project-Home) page

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-10%2015-12-31.png)

By clicking the Start Population Clustering analysis button you will launch the population clustering. When finished a cross-entropy profile will appear in the main panel. The cross entropy profile will help you choose the best number of populations for you sample. Please refer to the [tess3r](https://github.com/BioShock38/TESS3_encho_sen) manual for suggestion on choosing the best number of populations.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-05-10%2015-18-26.png)

After the analysis is finished you can select the best number of k and click on the Download Results button. By clicking the button a new folder named Population_structure will be created. The Q matrix, cross-entropy profile and population structure barplot and map interpolation will be downloaded into this folder.

Continue to the [next step](https://github.com/aariani/easyLG/wiki/Selection-Scan)