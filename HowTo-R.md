# DGE Analysis in R
Differential gene expression analysis (DGE) identifies genes whose expression levels change between two or more conditions. RNA sequencing
(RNA-seq) is a high-throughput method for sequencing RNA molecules. RNA-seq reveals the gene expression, or the transcriptome, of the sample at 
a specific time. DGE analysis allows researchers to compare expression data across different groups, times, or treatments to uncover biological pathways, biomarkers, treatment responses, and much more! Here we will use R to analyze publicly available RNAseq data to explore and replicate RNAseq work from a study.

# Getting Started with R
Working in R starts with downloading R! Download R at https://cran.r-project.org/. Be sure to download the correct version of R for your device. If you are on a Windows device, you can download the base package.

We worked in R through RStudio. RStudio is R is an integrated development environment (IDE) for working with the programming language R.
Now with R downloaded, you can download and use RStudio at https://docs.posit.co/ide/user/?ref=rstudio-legacy#rstudio-ide-oss-downloads. 

# DGE Workflow
## Getting the Data
Conducting the DGE analysis in R requires downloading a dataset with RNA-seq information from a place like NCBI's GEO database. Make sure that while looking through these data files, you look for supplementary files in .txt format. Be sure that the supplementary file you download is the gene counts and not another type of data. There may be a lot of metadata in your dataset. That is okay, but you will likely need to attend to that later.

From here, you can extrapolate from your dataset and make a .tsv document (via something like Google Sheets or Excel) that includes the samples (which you can take from the sample row names in your gene counts' data-sheet), and what was being tested with those samples.

## Working in R
Finally, you can open up RStudio and begin the Harvard tutorial at https://informatics.fas.harvard.edu/resources/tutorials/differential-expression-analysis/#differential-expression-analysis-a-worked-example-in-r. The tutorial recites this as well, but you need to download packages before you can get started so you can run the scripts correctly. The packages you need to download are tidyverse, edgeR, limma, and ggrepel. To download tidyverse onto your device, you can use the install.packages tool:
```
install.packages("tidyverse")
Before installing packages through BiocManager, make sure BiocManager is installed in R. If it is not already installed, run the following command:

```r
install.packages("BiocManager")
```

This will allow you to install the Bioconductor packages needed for differential gene expression analysis.
```
You'll need to install the remaining packages through BiocManager, so the code will look like:
```
BiocManager::install("limma","edgeR","ggrepel")
```
You may also need to use BiocManager separately for each of the packages if you receive an error code for trying to download them all at once with BiocManager. 

After the packages are installed, you will need load them into your current session in order to use their functions. You can use the library() function for this. An example of that code would look like:
```
library("limma")
```
You'll also want to make sure to set your working directory in R to the same place that the files you'll be working with are. If you don't, the program will not be able to find the files you want to work with as you begin writing your code, and you will receive an error message. You can set your working directory using the setwd() command.
```
setwd("your directory')
```
Alternatively, if you are working in RStudio you can go to Session > Set Working Directory and define your directory there.

From here, the tutorial can be followed step by step, though you may want to make sure that the metadata in your dataset isn't causing errors down the road. If it does result in errors, you can take off the columns of metadata by nulling various columns of the dataset. What is important to have in your dataset is the gene ID and row names that correspond to your .tsv file that you made earlier on. After you have read your table in R and piped it into expression_data, you can null a column in R by using the format:
```
expression_data$gene_name=NULL
```
Another problem that might come about with too much metadata is the data getting hard to read with additional spaces and semicolons. You might need to manually go into the read.table function and specify that a tab is the separator of the columns and specify which characters close text strings. For example:
```
expression_data <-read.table("GSE319495_gene_count.txt",header=TRUE,row.names="gene_id",sep="\t",quote="")
```
### Checking the Data

Before continuing with the differential gene expression analysis, it is helpful to verify that the dataset was imported correctly. The following commands can be used to inspect the data in R:

```r
head(expression_data)
dim(expression_data)
str(expression_data)
```

The head() function displays the first few rows, dim() shows the number of rows and columns, and str() provides information about the structure and data types. These commands can help identify formatting issues before proceeding with the analysis.

Once you've cleared up this information, you should be able to run through the Harvard tutorial smoothly! When copying and pasting from the Harvard tutorial, you will need to change the terms used to match the terms that are pertinent to your dataset.

Happy coding!
