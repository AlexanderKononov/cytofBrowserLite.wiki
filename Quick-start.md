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

## Gating
Cells can be manually gated to cell types. To this, go to the "Gating" section. 
The first tab (1) in the control panel serves to draw an interactive 2D cells density plot.
Choose the group of cells which you would like to use (2) (From the start "all_cells" group just available. Further, the new gated cell groups will appear in the drop-down menu). Choose the markers for X and Y  axes (3) of the density plot and click the "Plot for gating" button (4).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki3_CB.jpg?raw=true)

The demand density plot will appear on the right side block (1). Each cell of the chosen group is presented as a dot. The high cell density regions of the figure are represented as coloured spots. Colour represents the density magnitude. grab the target region of the figure by mouse (2) (push and drag the left mouse button). When demanded cell population will be chosen you can name it (3) (optionally) and allocate it as a gate by clicking the "Gate chosen cells" button (4).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki4_CB.jpg?raw=true)

When all demanded cell groups will be allocated to the separate gates these gates can be transformed into the annotation. For this transformation, open the "Gate management" tab in the control panel block (1). Then choose the method of transforming (2) (For start and for majority case the "Gates squeezing" method is most appropriate). Then choose the allocated gates from the drop-down menu which would you like to transform to cell groups within the new annotation (3). You can name the new annotation (4) (optional). Click the button "Convert" (5).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki5_CB.jpg?raw=true)

After the transformation of gates to the new annotation, the annotations can be seen in the left down additional blocks with statistic and meta information in the tab "Annotations" (1). The new annotation will be added as an additional column. Gates will be transformed into annotation categories and will be noted by different colours (2).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki6_CB.jpg?raw=true)

This manually allocated annotation will be available for other sections.


