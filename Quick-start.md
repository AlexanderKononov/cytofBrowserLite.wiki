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

## Clustering
The cells can be annotated by the unsupervised clustering method. CytofBrowser uses the FlowSOM algorithm to the clustering data.
Open the "Clustering" section. The most straightforward way to do so is using the auto-clustering approach.
 Choose the "automatically detect optimum" in the section of choosing the number of clusters (1). Then you can exclude markers that you would like to do not use for clustering (2) (optional) (You can exclude technical markers or you can leave only lineage markers). Click the button "Clustering" (3).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki7_CB.jpg?raw=true)

After a minute or few minutes, the program will draw the scatter plot into the right side block (1).
Allocated clusters will be noted by colours. You can save the plot by the drop-down menu at top of the block (2). This figure also allows using of other annotation or marker enrichments as colour representation (3). 

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki8_CB.jpg?raw=true)

Additionally, the program estimates the similarity between allocated clusters and represent it as a graph net (1). Nodes on the graph represent the clusters. You can hover the mouse over the node and see the information about the relevant cluster (2). Also, you can click on the node and the cells of the relevant cluster will be emphasized in the top scatter plot (3).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki9_CB.jpg?raw=true)

Clusters abundances across the analyzed samples can be examined in the down left block of statistic and meta information in the "Abundance" tab (1). Each column represents the samples, clusters noted by different colours (2). The abundance plot can be saved by the drop-down menu (3).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki10_CB.jpg?raw=true)

## Annotation
Groups allocated by clustering can be renamed. The most efficient way is using the "Annotation" section.
On the top of the main block, you can change the number of scatter plots for simultaneous representation (1). You can change the annotation used for colouring For each plot separately (2). For example, one plot coloured by clusters annotation and other plots coloured by enrichments of lineage markers. According to observe data write the new names for cell population within the choused annotation (3). Click the "Rename" button to rename all cell groups at the time (4).

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/wiki11_CB.jpg?raw=true)

## Enrichments
Section "Enrichments" allowed to examine markers enrichment across the different cell populations.
The first part of the section is present a  heatmap plot. You can change the annotation used in the heatmap.  Annotation's cell groups represent rows in the heatmap. Markers represent columns. You can save the figure by the same way, by using the drop-down menu of the top-right button.

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/12.jpg?raw=true)

The down part of the section represents the marker enrichment deconvolution plot. Choose the marker to detail examination in the top-left drop-down menu. The deconvolution plot shows the enrichment of the target market across each cell population within each sample. Columns are the samples, rows are the cell populations (annotation to cell population can be chosen by top drop-down menu). Enrichment is represented by colour. Additionally the abundance of each cell population represented by a fraction on the relevant tile. Hence the sum of fraction for each column (for each whole sample) is equal to 1.

![](https://github.com/AlexanderKononov/cytofBrowserLite/blob/master/img/13.jpg?raw=true)

 
