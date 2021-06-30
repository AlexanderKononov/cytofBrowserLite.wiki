# Quick start with CytofBrowser

## Installation
To install the package open the R or Rstudio.
Copy the code in the console and run it:
``` r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
    
if (!requireNamespace("devtools", quietly = TRUE))
    install.packages("devtools")
    
devtools::install_github("AlexanderKononov/cytofBrowserLite")
```
## Run the program
To run the CytofBrowser copy the code in the console and run it:
``` r
cytofBrowser::cytofBrowserGUI()
```
## Upload data
To upload data use the "Data" section in the main menu (1). 
For acquainted the build-in dataset can be used. For this click the "build-in dataset" switcher (2).
Then click the button "Upload files" (3).

You can also use your own data. For this purpose click the "Select FCS files" button (4). Then find and select files of your interest. (You can use "Ctrl" or "Shift" buttons to choose files in an irregular order.)
Then click the button "Upload files" (3).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki_CB_1.jpg?raw=true)

During data loading, CytofBrowser automatically pre-processes data and prepare the visualisation plots.

## Data examination
When data were uploaded It can have the sense to check how data were represented on scatter plot (1). The scatter plot colours cells according to marker enrichment. You can switch between markers by the drop-down menu (2).
The drawing picture can be also adjusted by settings in the dropdown menus (3). Figures can be saved (4).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki_CB_2.jpg?raw=true)

The numbers of cells per sample can be checked by bar plot figure. The distributions of marker enrichments can be checked by density plots.

