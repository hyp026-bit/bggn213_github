# Class_12
Hyun Seo Park

## Bakground

The data for this hands on session comes from a puyblished RNA-seq
experiment where airway smooth muscle cells were treated with
dexamethasone a synthetic glucocorticoid steroid with anti-inflamatory

## Data Import

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names = 1)

metadata <- read.csv("airway_metadata.csv")
```

> Q1. How many genes are in this dataset

``` r
nrow(counts)
```

    [1] 38694

``` r
head(metadata)
```

              id     dex celltype     geo_id
    1 SRR1039508 control   N61311 GSM1275862
    2 SRR1039509 treated   N61311 GSM1275863
    3 SRR1039512 control  N052611 GSM1275866
    4 SRR1039513 treated  N052611 GSM1275867
    5 SRR1039516 control  N080611 GSM1275870
    6 SRR1039517 treated  N080611 GSM1275871

> Q2. How many total samples (experiments) and of those how many
> “controls” samples are there?

``` r
nrow(metadata)
```

    [1] 8

``` r
table(metadata$dex)
```


    control treated 
          4       4 

## Analysis

let’s extract out just the “control” samples and then a seperate
data.frame with the “treatment” samples.

``` r
control.inds <- metadata$dex == "control"
control.counts <- counts[,control.inds]
```

``` r
head(control.inds)
```

    [1]  TRUE FALSE  TRUE FALSE  TRUE FALSE

``` r
head(control.counts)
```

                    SRR1039508 SRR1039512 SRR1039516 SRR1039520
    ENSG00000000003        723        904       1170        806
    ENSG00000000005          0          0          0          0
    ENSG00000000419        467        616        582        417
    ENSG00000000457        347        364        318        330
    ENSG00000000460         96         73        118        102
    ENSG00000000938          0          1          2          0

``` r
control <- metadata[metadata[,"dex"]=="control",]
control.counts <- counts[ ,control$id]
control.mean <- rowSums( control.counts )/4 
head(control.mean)
```

    ENSG00000000003 ENSG00000000005 ENSG00000000419 ENSG00000000457 ENSG00000000460 
             900.75            0.00          520.50          339.75           97.25 
    ENSG00000000938 
               0.75 

``` r
treated.counts <- counts[ , metadata$dex == "treated"]
```

``` r
control.means <- rowMeans(control.counts)
treated.means <- rowMeans(treated.counts)

meancounts <- data.frame(control.means, treated.means)
head(meancounts)
```

                    control.means treated.means
    ENSG00000000003        900.75        658.00
    ENSG00000000005          0.00          0.00
    ENSG00000000419        520.50        546.00
    ENSG00000000457        339.75        316.50
    ENSG00000000460         97.25         78.75
    ENSG00000000938          0.75          0.00

``` r
plot(meancounts)
```

![](Class-12_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
library("ggplot2")
ggplot(meancounts) +
  aes(control.means, treated.means) +
  geom_point(alpha=0.2)
```

![](Class-12_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
  scale_x_log10()
```

    <ScaleContinuousPosition>
     Range:  
     Limits:    0 --    1

``` r
  scale_y_log10()
```

    <ScaleContinuousPosition>
     Range:  
     Limits:    0 --    1

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class-12_files/figure-commonmark/unnamed-chunk-14-1.png)

We often use the concept of “fold change” htis is just the log fraction
of treated over control

``` r
log2(4/20)
```

    [1] -2.321928

``` r
meancounts$log2fc <- log2(meancounts$treated.means/ meancounts$control.means)

head(meancounts)
```

                    control.means treated.means      log2fc
    ENSG00000000003        900.75        658.00 -0.45303916
    ENSG00000000005          0.00          0.00         NaN
    ENSG00000000419        520.50        546.00  0.06900279
    ENSG00000000457        339.75        316.50 -0.10226805
    ENSG00000000460         97.25         78.75 -0.30441833
    ENSG00000000938          0.75          0.00        -Inf

The odd Nan and -Inf values in here are all due to the zero count genes
that we need to remove before doing any real analysis - as we can’t say
anything about them anyway (we have no data!)

``` r
to.keep <- rowSums(meancounts[,1:2]) > 10
mycounts <- meancounts[to.keep, ]
```

> Q. How many genes do we have left after this filter

``` r
dim(mycounts)
```

    [1] 16490     3

> Q. How many genes are “up regulated” with a log2fc \>= +2

``` r
sum(mycounts$log2fc >= 2)
```

    [1] 127

## DESeq analysis

Ok lets do this properly and put some stats behind these numbers…

``` r
library(DESeq2)
```

For DESeq we need to supply 3 things in a very specific data structure:

- countData (our counts)
- colData (our metadata)
- design (the setup of our experiments)

``` r
dds <- DESeqDataSetFromMatrix(countData = counts,
                              colData = metadata,
                              design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163035
    ENSG00000000005        NA
    ENSG00000000419  0.176032
    ENSG00000000457  0.961694
    ENSG00000000460  0.815849
    ENSG00000000938        NA

``` r
20000 *  0.05
```

    [1] 1000

Multiple testing issues

## Save our resutls

``` r
write.csv(res, file="my_results.csv")
```

## Summary results figure

A common summary figure combines log2 fold changes with adjusted
P-values and is called a Volcano plot:

``` r
ggplot(res) + 
  aes(log2FoldChange,-log(padj)) +
  geom_point() +
  geom_vline(xintercept = c(+2,-2), col="red") +
  geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class-12_files/figure-commonmark/unnamed-chunk-26-1.png)

lets add some color to be less boring

``` r
my_cols <- rep("hotpink", nrow(res))
my_cols[res$log2FoldChange >= 2] <- "purple"
my_cols[res$log2FoldChange <= -2] <- "green"
my_cols[ res$padj > 0.05 ] <- "hotpink"

ggplot(res) + 
  aes(log2FoldChange,-log(padj)) +
  geom_point(col = my_cols) +
  geom_vline(xintercept = c(+2,-2), col="red") +
  geom_hline(yintercept = -log(0.05), col = "red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class-12_files/figure-commonmark/unnamed-chunk-27-1.png)

``` r
x <- c(5,1,NA,NA,NA)
mean(x, na.rm=T)
```

    [1] 3

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

``` r
res$symbol <- mapIds(org.Hs.eg.db,
                     keys=row.names(res), # current IDs
                     keytype="ENSEMBL", # current IDs format
                     column="SYMBOL",) # The new format I want to map to
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$genename <- mapIds(org.Hs.eg.db,
                     keys=row.names(res), # current IDs
                     keytype="ENSEMBL", # current IDs format
                     column="GENENAME",) # The new format I want to map to
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db,
                     keys=row.names(res), # current IDs
                     keytype="ENSEMBL", # current IDs format
                     column="ENTREZID",) # The new format I want to map to
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 9 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj      symbol               genename      entrez
                    <numeric> <character>            <character> <character>
    ENSG00000000003  0.163035      TSPAN6          tetraspanin 6        7105
    ENSG00000000005        NA        TNMD            tenomodulin       64102
    ENSG00000000419  0.176032        DPM1 dolichyl-phosphate m..        8813
    ENSG00000000457  0.961694       SCYL3 SCY1 like pseudokina..       57147
    ENSG00000000460  0.815849       FIRRM FIGNL1 interacting r..       55732
    ENSG00000000938        NA         FGR FGR proto-oncogene, ..        2268

``` r
write.csv(res, file="my_results_annotated.csv")
```
