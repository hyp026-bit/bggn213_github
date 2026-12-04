# Class 19: Pertussis Mini Project
Hyun Seo Park

- [Background](#background)
- [Import Data](#import-data)
- [Data Visualization](#data-visualization)
- [Side-note: Working with dates](#side-note-working-with-dates)
- [Joining Multiple tables](#joining-multiple-tables)
- [Focus in IgG only](#focus-in-igg-only)

## Background

Pertussis (also known as whooping cough) is a respiratory infection
caused by the bacterium *Bordetella pertussis*.

People of any age can become infected, but it is most dangerous for
infants under one year old.

## Import Data

``` r
library(readr)
library(ggplot2)

cdc <- read_csv("pertussis.csv")

head(cdc)
```

    # A tibble: 6 × 3
       Year  Cases Status   
      <dbl>  <dbl> <chr>    
    1  1922 107473 Finalized
    2  1923 164191 Finalized
    3  1924 165418 Finalized
    4  1925 152003 Finalized
    5  1926 202210 Finalized
    6  1927 181411 Finalized

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line. See example below.

## Data Visualization

``` r
library(ggplot2)

baseplot <- ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() +
geom_vline(xintercept = 1946, col="blue")
```

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

``` r
baseplot +
  geom_vline(xintercept = 1992, col = "red") +
  geom_vline(xintercept = 1978, col = "darkgreen")
```

![](Class_19_files/figure-commonmark/unnamed-chunk-3-1.png)

Childrens born before the red line were given the bacterial vaccine and
those who were born after it did not(Got the AP) requireing additional
vaccinations called “Boosters”

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

Immunity might be wearing off, testing technology could have improved to
measure the patients. Waning of immunity in adolescents originally
primed as infants with the newer aP vaccine as compared to the older wP
vaccine

**N.B Key question for the field**

\[Why does aP induced protection wane faster than wP induced protection.
What is missing and how can we add it back\]

\##CMI-PB

The CMI-PB project aims to help answer this big question by making data
about the immune response to Pertussis booster (PB) shots avaliable.

The project website returns data via a JSON format API that we can read
with the help of the **jsonlite** package.

I can install the package with the following command:
‘install.packages(“jsonlite”)’

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", simplifyVector = TRUE)

head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

How many subjects are in this dataset?

``` r
nrow(subject)
```

    [1] 172

> Q4. How many aP and wP subjects are in this dataset?

``` r
table(subject$infancy_vac)
```


    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```


    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

## Side-note: Working with dates

``` r
library(lubridate)

today()
```

    [1] "2026-12-04"

How old am I

``` r
today() - mdy("01-09-2002")
```

    Time difference of 9095 days

How old is Barry

``` r
today() - dmy("22-06-1978")
```

    Time difference of 17697 days

``` r
time_length( today() - mdy("01-09-2002"), "years")
```

    [1] 24.90075

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different? TipHint

``` r
subject$age <- time_length(today() - ymd(subject$year_of_birth), "years")
avg_age_wp <- mean(subject$age[subject$infancy_vac == "wP"], na.rm = T)
avg_age_wp
```

    [1] 37.57008

``` r
avg_age_ap <- mean(subject$age[subject$infancy_vac == "aP"], na.rm = T)
avg_age_ap
```

    [1] 28.81937

``` r
#iii) they are different by around 9 years
```

> Q8. Determine the age of all individuals at time of boost? TipHint

``` r
subject$age_at_boost <- time_length(ymd(subject$date_of_boost) - ymd(subject$year_of_birth), "years")
```

``` r
head(subject$age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

![](Class_19_files/figure-commonmark/unnamed-chunk-16-1.png)

## Joining Multiple tables

``` r
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE)

head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

To make sense of this data and be able to ask questions that use data
from multople database tables I need to “merge” or “join” the ‘subject’
and ’specimen’talbes together.

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
library(dplyr)

meta <- inner_join(subject, specimen)

head(meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset      age age_at_boost specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
    2    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           2
    3    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           3
    4    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           4
    5    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           5
    6    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE)

abdata <- inner_join(meta, titer)
dim(abdata)
```

    [1] 61956    22

``` r
head(abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset      age age_at_boost specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
    2    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
    3    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
    4    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
    5    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
    6    1986-01-01    2016-09-12 2020_dataset 40.92266     30.69678           1
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                           -3                             0         Blood
    5                           -3                             0         Blood
    6                           -3                             0         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgE               FALSE   Total 1110.21154       2.493425 UG/ML
    2     1     IgE               FALSE   Total 2708.91616       2.493425 IU/ML
    3     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    4     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    5     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    6     1     IgE                TRUE     ACT    0.10000       1.000000 IU/ML
      lower_limit_of_detection
    1                 2.096133
    2                29.170000
    3                 0.530000
    4                 6.205949
    5                 4.679535
    6                 2.816431

How many isotypes are in the dataset

``` r
table(abdata$isotype)
```


      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q. How many different antigens

``` r
table(abdata$antigen)
```


        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> Q. Make a quick boxplot of MFI_normalized vs antigen

``` r
ggplot(abdata) +
         aes(MFI_normalised, antigen) +
         geom_boxplot()
```

![](Class_19_files/figure-commonmark/unnamed-chunk-23-1.png)

## Focus in IgG only

``` r
igg <- abdata |>
  filter(isotype == "IgG")
```

``` r
ggplot(igg) +
         aes(MFI_normalised, antigen) + 
         geom_boxplot()
```

![](Class_19_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q. Is there any obvious difference between aP and wP folks?

``` r
ggplot(igg) +
         aes(MFI_normalised, antigen, col=infancy_vac) + 
         geom_boxplot()
```

![](Class_19_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
ggplot(igg) +
         aes(MFI_normalised, antigen, col=infancy_vac) + 
         geom_boxplot() + 
  facet_wrap(vars(infancy_vac), nrow = 2)
```

![](Class_19_files/figure-commonmark/unnamed-chunk-27-1.png)

There is no clear differnence at this level of detail for aP and wP
subjects…

what about over time - we can facet by ‘visit’:

``` r
ggplot(igg) +
         aes(MFI_normalised, antigen, col=infancy_vac) + 
         geom_boxplot() + 
  facet_wrap(vars(visit), nrow = 2) + 
  xlim(c(0,45))
```

![](Class_19_files/figure-commonmark/unnamed-chunk-28-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like.

Below I picked a “control” antigen (“OVA”, that is not in our vaccines)
and a clear antigen of interest (“FIM2/3”, one of the key virulence
factors produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("OVA", "PT", "FIM2/3", "FHA")) |>
ggplot() +
         aes(MFI_normalised, antigen, col=infancy_vac) + 
         geom_boxplot() +
  xlim(c(0,45)) +
  facet_wrap(vars(visit))
```

![](Class_19_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class_19_files/figure-commonmark/unnamed-chunk-30-1.png)

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line()
```

![](Class_19_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q, Add a trend line with ‘geom_smooth()’ for both aP and wP subjects.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x = planned_day_relative_to_boost,
        y = MFI_normalised,
        col = infancy_vac,
        group = subject_id) +
    geom_point() +
    geom_line() +
    geom_smooth(aes(group = infancy_vac), se = FALSE) +
    geom_vline(xintercept = 0, linetype = "dashed") +
    geom_vline(xintercept = 14, linetype = "dashed") +
    labs(title = "2021 dataset IgG PT",
         subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class_19_files/figure-commonmark/unnamed-chunk-32-1.png)
