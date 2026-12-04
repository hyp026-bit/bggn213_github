# Class 06: R functions
Hyun Seo Park

- [Background](#background)
- [A first function](#a-first-function)
- [A DNA sequence generator](#a-dna-sequence-generator)
  - [Optional format switch](#optional-format-switch)

### Background

All functions in R have at least 3 thigns: - a *name*(we pick this and
use it to call the fucntion) - input *arguments*(one or more comma
seperated inputs) - the *body* (the lines of R code that do the work)

## A first function

Let’s write a function to add some numbers

``` r
add <- function(x, y=0, z=0){
  x + y + z
}
```

We can test it out

``` r
add(49283949384,9802938248)
```

    [1] 59086887632

``` r
add(c(1,3,092093), 19289)
```

    [1]  19290  19292 111382

``` r
add(100)
```

    [1] 100

``` r
add(1, 100, 10)
```

    [1] 111

Function arguments can be *required* or optional. This just means they
have a default fall back value that is used if the user does not supply
one (like our ‘y’ input above)

R has the ability to take any number of inputs that you don;t have to
spell out like our `x`, `y` and `z` via `...`

``` r
adds <- function(x, ...) {
  x + sum(...)
}
```

``` r
adds(1,2,2,3,4,5,123123,123123434,12,3234,234,23,42,4,235,235,234,234,23,4,62345,2,45)
```

    [1] 123313480

``` r
add_silly <- function(x, y=0, z=0){  
  ans <- x + y + z
  x
  return(ans)
  }
```

``` r
add_silly(1,100)
```

    [1] 101

We can explicitly output or **return** a value from a function with the
special function ‘return()’. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences if a user
specified length.

A useful function to get use started here is the base R `sample()`
function.

``` r
sample(x=1:18, size=2)
```

    [1] 18 10

``` r
sample(c("A","T","G","C"), size=19, replace = TRUE)
```

     [1] "T" "C" "T" "T" "A" "A" "A" "G" "A" "A" "G" "A" "A" "T" "G" "C" "A" "C" "A"

This is our working “snipet” of code that does what we want so lets make
it a function

``` r
generate_dna <- function(seqlength = 25) {
  sample(c("A","T","G","C"), replace = TRUE, size=seqlength)
  }
```

``` r
generate_dna(60)
```

     [1] "C" "C" "T" "G" "A" "T" "A" "G" "A" "C" "C" "T" "A" "A" "A" "T" "A" "G" "T"
    [20] "G" "A" "G" "T" "A" "T" "C" "A" "C" "A" "C" "A" "G" "G" "G" "A" "C" "C" "A"
    [39] "C" "T" "A" "A" "G" "C" "C" "T" "G" "G" "G" "A" "T" "G" "T" "G" "T" "C" "C"
    [58] "A" "T" "A"

### Optional format switch

At the minute our lovely function retures sequences like “G” “C” “T” “A”
“T” “T” “G” “T” “C” “A” “T” “T” “A” “A” “G” “C” “A” “G” “G” “A” i.e a
multi element character vector with one nucleotide per element of the
vector.

We may want it to look like GCTATTGTCATTAAGCAGGA whcih will likely be
more useful.

A base R function that might help us here is `paste()`

``` r
help("paste")
```

d

``` r
paste(c("A", "G", "T"), collapse = "")
```

    [1] "AGT"

``` r
generate_dna <- function(seqlength = 25) {
  sample(c("A","T","G","C"), replace = TRUE, size=seqlength)
  }
```

``` r
generate_dna(9)
```

    [1] "C" "C" "A" "T" "G" "A" "G" "T" "C"

``` r
paste(generate_dna(9), collapse = "")
```

    [1] "GAGGTTGGC"

``` r
generate_dna <- function(seqlength = 25) {
  n <- sample(c("A","T","G","C"), size=seqlength, replace = TRUE)
  paste(n, collapse="")
  }
```

``` r
generate_dna()
```

    [1] "ACTACCCAGCCTGTTTACAGTTACA"

``` r
generate_dna <- function(seqlength = 25, fasta=TRUE) {
  
  n <- sample(c("A","T","G","C"), size=seqlength, replace = TRUE)
  cat("Hello...")
  if(fasta){
    cat("... is it me your looking for...")
    n <- paste(n, collapse="")
    }
  return(n)
  }
```

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello...... is it me your looking for...

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello...... is it me your looking for...

``` r
print(x)
```

    [1] "GTGGCG"

``` r
generate_dna <- function(seqlength = 25, fasta=TRUE) {
  
  n <- sample(c("A","T","G","C"), size=seqlength, replace = TRUE)

  if(fasta){
    id <- paste(">len", seqlength, sep="")
    n <- paste(n, collapse="")
    
    cat(id,n,sep="\n")
    }
  return(n)
  }
```

``` r
x <- generate_dna(7)
```

    >len7
    TTATTAC

> Q. Write a function called ‘generate_protein()’ that makes random
> peptide sequences of a user specified lenght in FASTA format?

``` r
amino_acids <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
```

``` r
generate_protein <- function(seqlength = 25, fasta=TRUE) {
  
  aa <- sample(c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V"), size=seqlength, replace = TRUE)

  if(fasta){
    id <- paste(">len", seqlength, sep="")
    aa <- paste(aa, collapse="")
    
    cat(id,aa,sep="\n")
    }
  return(aa)
  }
```

``` r
x <- generate_protein(20)
```

    >len20
    VDDFIWVMPLHNSSYWNWNI

``` r
x
```

    [1] "VDDFIWVMPLHNSSYWNWNI"

> Q. Use our new “generate_protein” function to make a serioes of random
> proitein sequences ranging from 6 to 13 amino acids in lenght

``` r
x <- generate_protein(6)
```

    >len6
    DLDMGR

``` r
x <- generate_protein(7)
```

    >len7
    NVCCIWI

``` r
x <- generate_protein(8)
```

    >len8
    LQGVEHKH

``` r
for(i in 6:13) {
  x <generate_protein(i)
}
```

    >len6
    RRFVFY
    >len7
    GDFTMVM
    >len8
    MAMQAIDD
    >len9
    SPFLGWMPI
    >len10
    RSNGGWAWER
    >len11
    VHYDMDYMMQN
    >len12
    KVHHYRAGKECT
    >len13
    QHSFKFFFWYNKD

Another very R specific way to do this is with the `sapply()` function:

``` r
help(sapply)
```

``` r
x <- sapply(6:13,generate_protein)
```

    >len6
    FALFQI
    >len7
    CAKWICP
    >len8
    WILQMDQI
    >len9
    HHDGVTQGH
    >len10
    EQLIADKFTG
    >len11
    RAGMKEPNYAA
    >len12
    ENDIEQYMTCPK
    >len13
    PWIIVYTREAMPK

> Q. Are these sequences unique in Nature

| Length | %Cov | %Ide   | Unique |
|--------|------|--------|--------|
| 6      | 100  | 100    | No     |
| 7      | 100  | 100    | No     |
| 8      | 100  | 100    | No     |
| 9      | 100  | 88.89  | Yes    |
| 10     | 100  | 81.82  | Yes    |
| 11     | 67   | 100.00 | Yes    |

These sequences are similar to
