In this panel you will be able to identify the annotated genes near the SNPs identified as significant in the [Selection Scan step](https://github.com/aariani/easyLG/wiki/Selection-Scan).

For running the analysis you will need to load a GFF3 file with the annotations of the genome you used for SNPs calling, and one of the csv files created by the Population differentiation or Association analysis during the [Selection Scan step](https://github.com/aariani/easyLG/wiki/Selection-Scan).

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-07-28%2015-02-58.png)

After loading the required file a table will appear in the main panel with the genes closest to significant SNPs, along with their location in the genome and the distance from the SNPs. You can filter the results by specify also the maximum distance in Kb (default 5Kb), the P value threshold of significance (default 0.05), and if you want to use corrected P values (default) or not.


![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-07-28%2015-14-32.png)

By clicking on the Export Results button the table shown in the main panel will be downloaded to the SNPs_annotation folder.