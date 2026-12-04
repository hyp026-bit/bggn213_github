# Class_07


## Background

Today we will explopre some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called ‘kmeans()’

Before going to deep let’s make up some data to cluster where we know
what the answer should be. For this we can use the ‘rnorm()’ function.

``` r
help("rnorm")
```

``` r
rnorm(10)
```

     [1] -0.11498040  1.03891885  0.43903635 -0.60871408  2.38341745  0.86704787
     [7]  0.08992534 -1.84699590  1.80940729 -0.38903822

``` r
hist(rnorm(10000))
```

![](Class_07_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q. Return 30 number centered at +3

``` r
x <- c(rnorm(30, mean = +3), rnorm(30, mean = -3))
x
```

     [1]  2.04549350  3.45643193  4.21920139  3.21570540  1.79255920  3.92302467
     [7]  3.47339451  3.93978508  0.89180090  2.31651089  2.83517729  4.55662259
    [13]  3.86830950  0.80912771  2.67670386  2.25196471  1.57372350  2.90480844
    [19]  1.63324957  2.63489514  3.96605755  3.66164712  2.74493516  3.42837130
    [25]  2.66523035  3.09077785  3.18841887  3.84735605  2.87823464  4.26188336
    [31] -1.27602528 -0.66661090 -5.88530397 -3.42890210 -3.55955871 -3.33127414
    [37] -2.23023013 -3.76230494 -0.03737645 -3.07692417 -3.34182457 -3.24312561
    [43] -3.16128343 -0.39558312 -2.02799590 -3.03435601 -4.05267101 -0.86210670
    [49] -2.93847916 -3.79802325 -1.89795568 -3.08482118 -2.52010825 -3.07316378
    [55] -2.49132535 -4.49969552 -2.91109116 -2.86736125 -2.53237349 -0.97819262

``` r
hist(x)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
z <- cbind(x=x, y=rev(x))
z
```

                    x           y
     [1,]  2.04549350 -0.97819262
     [2,]  3.45643193 -2.53237349
     [3,]  4.21920139 -2.86736125
     [4,]  3.21570540 -2.91109116
     [5,]  1.79255920 -4.49969552
     [6,]  3.92302467 -2.49132535
     [7,]  3.47339451 -3.07316378
     [8,]  3.93978508 -2.52010825
     [9,]  0.89180090 -3.08482118
    [10,]  2.31651089 -1.89795568
    [11,]  2.83517729 -3.79802325
    [12,]  4.55662259 -2.93847916
    [13,]  3.86830950 -0.86210670
    [14,]  0.80912771 -4.05267101
    [15,]  2.67670386 -3.03435601
    [16,]  2.25196471 -2.02799590
    [17,]  1.57372350 -0.39558312
    [18,]  2.90480844 -3.16128343
    [19,]  1.63324957 -3.24312561
    [20,]  2.63489514 -3.34182457
    [21,]  3.96605755 -3.07692417
    [22,]  3.66164712 -0.03737645
    [23,]  2.74493516 -3.76230494
    [24,]  3.42837130 -2.23023013
    [25,]  2.66523035 -3.33127414
    [26,]  3.09077785 -3.55955871
    [27,]  3.18841887 -3.42890210
    [28,]  3.84735605 -5.88530397
    [29,]  2.87823464 -0.66661090
    [30,]  4.26188336 -1.27602528
    [31,] -1.27602528  4.26188336
    [32,] -0.66661090  2.87823464
    [33,] -5.88530397  3.84735605
    [34,] -3.42890210  3.18841887
    [35,] -3.55955871  3.09077785
    [36,] -3.33127414  2.66523035
    [37,] -2.23023013  3.42837130
    [38,] -3.76230494  2.74493516
    [39,] -0.03737645  3.66164712
    [40,] -3.07692417  3.96605755
    [41,] -3.34182457  2.63489514
    [42,] -3.24312561  1.63324957
    [43,] -3.16128343  2.90480844
    [44,] -0.39558312  1.57372350
    [45,] -2.02799590  2.25196471
    [46,] -3.03435601  2.67670386
    [47,] -4.05267101  0.80912771
    [48,] -0.86210670  3.86830950
    [49,] -2.93847916  4.55662259
    [50,] -3.79802325  2.83517729
    [51,] -1.89795568  2.31651089
    [52,] -3.08482118  0.89180090
    [53,] -2.52010825  3.93978508
    [54,] -3.07316378  3.47339451
    [55,] -2.49132535  3.92302467
    [56,] -4.49969552  1.79255920
    [57,] -2.91109116  3.21570540
    [58,] -2.86736125  4.21920139
    [59,] -2.53237349  3.45643193
    [60,] -0.97819262  2.04549350

``` r
plot(z)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
k <- kmeans(z, centers = 2)
k$totss
```

    [1] 1109.884

> Q. How do you get at the main clustering results (i.e. the “clustering
> vector” a.k.a membership vector or “cluster”)

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

``` r
k$centers
```

              x         y
    1 -2.698868  2.958380
    2  2.958380 -2.698868

> Q. Make a reults figure showing our data colored by cluster membership
> and for bonus points add the cluster cneter in a different color

``` r
z <- cbind(x=x, y=rev(x))
z
```

                    x           y
     [1,]  2.04549350 -0.97819262
     [2,]  3.45643193 -2.53237349
     [3,]  4.21920139 -2.86736125
     [4,]  3.21570540 -2.91109116
     [5,]  1.79255920 -4.49969552
     [6,]  3.92302467 -2.49132535
     [7,]  3.47339451 -3.07316378
     [8,]  3.93978508 -2.52010825
     [9,]  0.89180090 -3.08482118
    [10,]  2.31651089 -1.89795568
    [11,]  2.83517729 -3.79802325
    [12,]  4.55662259 -2.93847916
    [13,]  3.86830950 -0.86210670
    [14,]  0.80912771 -4.05267101
    [15,]  2.67670386 -3.03435601
    [16,]  2.25196471 -2.02799590
    [17,]  1.57372350 -0.39558312
    [18,]  2.90480844 -3.16128343
    [19,]  1.63324957 -3.24312561
    [20,]  2.63489514 -3.34182457
    [21,]  3.96605755 -3.07692417
    [22,]  3.66164712 -0.03737645
    [23,]  2.74493516 -3.76230494
    [24,]  3.42837130 -2.23023013
    [25,]  2.66523035 -3.33127414
    [26,]  3.09077785 -3.55955871
    [27,]  3.18841887 -3.42890210
    [28,]  3.84735605 -5.88530397
    [29,]  2.87823464 -0.66661090
    [30,]  4.26188336 -1.27602528
    [31,] -1.27602528  4.26188336
    [32,] -0.66661090  2.87823464
    [33,] -5.88530397  3.84735605
    [34,] -3.42890210  3.18841887
    [35,] -3.55955871  3.09077785
    [36,] -3.33127414  2.66523035
    [37,] -2.23023013  3.42837130
    [38,] -3.76230494  2.74493516
    [39,] -0.03737645  3.66164712
    [40,] -3.07692417  3.96605755
    [41,] -3.34182457  2.63489514
    [42,] -3.24312561  1.63324957
    [43,] -3.16128343  2.90480844
    [44,] -0.39558312  1.57372350
    [45,] -2.02799590  2.25196471
    [46,] -3.03435601  2.67670386
    [47,] -4.05267101  0.80912771
    [48,] -0.86210670  3.86830950
    [49,] -2.93847916  4.55662259
    [50,] -3.79802325  2.83517729
    [51,] -1.89795568  2.31651089
    [52,] -3.08482118  0.89180090
    [53,] -2.52010825  3.93978508
    [54,] -3.07316378  3.47339451
    [55,] -2.49132535  3.92302467
    [56,] -4.49969552  1.79255920
    [57,] -2.91109116  3.21570540
    [58,] -2.86736125  4.21920139
    [59,] -2.53237349  3.45643193
    [60,] -0.97819262  2.04549350

``` r
plot(z, col = k$cluster)
points(k$centers, col="blue", pch=15, cex=50)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run Kmeans and cluster into 4 grps and show the results figure as
> above.

``` r
k <- kmeans(z, centers = 4)
k
```

    K-means clustering with 4 clusters of sizes 14, 16, 22, 8

    Cluster means:
              x         y
    1 -1.694409  3.312943
    2 -3.577770  2.648137
    3  2.995165 -3.310191
    4  2.857221 -1.017731

    Clustering vector:
     [1] 4 3 3 3 3 3 3 3 3 4 3 3 4 3 3 4 4 3 3 3 3 4 3 3 3 3 3 3 4 4 1 1 2 2 2 2 1 2
    [39] 1 2 2 2 2 1 1 2 2 1 1 2 1 2 1 2 1 2 2 1 1 1

    Within cluster sum of squares by cluster:
    [1] 23.688632 21.401618 33.964483  9.967266
     (between_SS / total_SS =  92.0 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
plot(z, col = k$cluster)
points(k$centers, col="blue", pch=15, cex=1)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q. Run kemans with different values of ‘centers’ between 1 and 10

``` r
ans <- NULL


for(i in 1:10){
  cat(i, "\n")
  k <- kmeans(z, centers = i)
  ans <- c(ans, k$tot.withinss)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
ans
```

     [1] 1109.88358  149.74982  118.80666   89.02200   79.82756   65.56344
     [7]   83.93247   42.39306   42.39861   36.89985

``` r
plot(ans)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-13-1.png)

plot(ans)

``` r
plot(ans, type = "o")
```

![](Class_07_files/figure-commonmark/unnamed-chunk-14-1.png)

## Hierarchial Clustering

The main function for Hierarchial Clustering in base R is called
‘hclust()’

This fucntion does not take our “raw” data for clustering rather you
must rpovide it with a “distance matrix” from your data

``` r
d <- dist(z)
hc <- hclust(d)
hc
```


    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-15-1.png)

There is a specific plot mothd for hclust resutls

``` r
plot(hc)
abline(h=8, col = "red")
```

![](Class_07_files/figure-commonmark/unnamed-chunk-16-1.png)

We can “cut” our dendrogram at a given height to yield groupings
(i.e. clusters). In R we do this with the `cutress()` function

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

we can also run ‘cutree()’ with ‘k=2’ instead of a give ‘h=height value’

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

``` r
plot(z, col = grps)
points(grps, col="blue", pch=15, cex=1)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-19-1.png)

## Principal Component Analysis (PCA)

Here we play with some silly data on the unhealthy eating habits of
folks from the UK.

## Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
#rownames(x) <- x[,1]
#x <- x[,-1]
```

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
axis(4, at=c(100, 1000))
```

![](Class_07_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class_07_files/figure-commonmark/unnamed-chunk-23-1.png)

A plot that is somewhat useful is a paris plot

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](Class_07_files/figure-commonmark/unnamed-chunk-24-1.png)

## PCA to the rescue

The main function in “base R” for PCA is called ‘prcomp()’

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
t(x)
```

              Cheese Carcass_meat  Other_meat  Fish Fats_and_oils  Sugars
    England      105           245         685  147            193    156
    Wales        103           227         803  160            235    175
    Scotland     103           242         750  122            184    147
    N.Ireland     66           267         586   93            209    139
              Fresh_potatoes  Fresh_Veg  Other_Veg  Processed_potatoes 
    England               720        253        488                 198
    Wales                 874        265        570                 203
    Scotland              566        171        418                 220
    N.Ireland            1033        143        355                 187
              Processed_Veg  Fresh_fruit  Cereals  Beverages Soft_drinks 
    England              360         1102     1472        57         1374
    Wales                365         1137     1582        73         1256
    Scotland             337          957     1462        53         1572
    N.Ireland            334          674     1494        47         1506
              Alcoholic_drinks  Confectionery 
    England                 375             54
    Wales                   475             64
    Scotland                458             62
    N.Ireland               135             41

``` r
pca <- prcomp( t(x) )
```

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure:

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange", "red", "blue", "darkgreen")) +
  theme_bw()
```

![](Class_07_files/figure-commonmark/unnamed-chunk-29-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1.

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) + 
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](Class_07_files/figure-commonmark/unnamed-chunk-31-1.png)
