## Before starting

Before starting please make sure you created a Project Folder with the variants file in VCF format and the coordinates file. **For Windows users you will need to create the Project Folder under the C:\User\YOURNAME\Documents\ folder**

## Start easyLG

For staring the easyLG app log into R and type:

`library(easyLG)`

`easyLG_app()`

When launching the easyLG_app within R you will be prompted to the Project Home page

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-04-20%2011-38-52.png)

In this page you will need to select the Project Folder and the variants file in VCF format.

## **IMPORTANT!!!!! If you already started a project and you want to perform other steps of the analysis you have to select the Project Folder each time you open the easyLG app**

When selecting the VCF file the app will automatically convert them in a suitable format for downstream analysis. An output of the conversion statistic will be shown below the Choose VCF file button. 

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-04-20%2011-51-59.png)

A new folder named 'Data_Conversion' with all the files will be create into the Project Folder.

Continue to the [next step](https://github.com/aariani/easyLG/wiki/Bioclimatic-Data)