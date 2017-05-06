In this panel you will be able to extract climatic data based on your coordinate file and process them the a Principal Component analysis

Please download the climatic data from the [WorldClim Database](http://www.worldclim.org/) in your system. Please download the data with the highest resolution (i.e. 30 seconds) for better results. **For Windows users you will need to download the files in a folder under the C:\User\YOURNAME\Documents\ folder**

You can choose between two sub-panels named Download and PCA.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-04-20%2012-11-45.png)

For performing the PCA step you will need to first download the data in the Download step.

## Download

In this sub-panel you can select which of the 19 climatic variables you want to download, a file with coordinates, and the directory where you already downloaded the climatic variables.

The Coordinated file should be a comma separated file (CSV) with Genotype ID, Latitude and Longitude in decimal format as shown in this table:

| Genotype | Latitude | Longitude |
| -------- | -------- | --------- |
| E2111 | 9.8666 | -84.1166 |

After uploading the coordinates file a world map with the positions of your points will be shown.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-04-20%2012-12-33.png)

After selecting the folder with the climatic data a table showing the values for each of your genotype will be shown below the map.

![](https://github.com/aariani/LGapp/blob/master/images/Screenshot%20from%202017-04-20%2012-13-36.png)

When clicking on the Download Bioclimatic Variables button the table will be downloaded into the Bioclimatic_Data folder.

## PCA