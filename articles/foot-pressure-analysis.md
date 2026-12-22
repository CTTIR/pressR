# Foot Pressure Analysis for Pedography and Gait Assessment

Package maintainer R. Heller ([ORCID
0000-0001-8006-9742](https://orcid.org/0000-0001-8006-9742))

![pressR logo](figures/logo.svg)![pressR logo](figures/logo-dark.svg)

The Zenodo DOI `10.5281/zenodo.21889954` is reserved for `pressR` and
will resolve after publication.

[![R-CMD-check](https://github.com/CTTIR/pressR/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/CTTIR/pressR/actions/workflows/R-CMD-check.yaml)
[![pkgdown](https://github.com/CTTIR/pressR/actions/workflows/pkgdown.yaml/badge.svg)](https://cttir.github.io/pressR/)
[![Codecov test
coverage](https://codecov.io/gh/CTTIR/pressR/branch/main/graph/badge.svg)](https://app.codecov.io/gh/CTTIR/pressR?branch=main)
[![Licence:
MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Lifecycle:
experimental](https://img.shields.io/badge/lifecycle-experimental-orange.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)

``` r

library(pressR)
```

Plantar-pressure measurement is used in pedography, gait analysis, and
diabetic-foot risk assessment. The workflow is illustrated using a
synthetic in-shoe insole trial.

``` r

trial <- pr_example_trial("insole")
trial
#> 
#> ── pr_trial ────────────────────────────────────────────────────────────────────
#> • System: "insole"
#> • Layout: "insole_standard"
#> • Frames: 250
#> • Duration: 4.98 s
#> • Sampling: 50 Hz
#> • Sensors: 99
#> • Subject: "EX01"
#> • Date: "2026-12-22"
#> • Condition: "walking"
```

## Gait cycle detection

``` r

cycles <- pr_calc_gait_cycles(trial)
cycles
#> # A tibble: 5 × 8
#>   cycle heel_strike_frame toe_off_frame heel_strike_time toe_off_time
#>   <int>             <int>         <int>            <dbl>        <dbl>
#> 1     1                 1            31                0         0.6 
#> 2     2                51            80                1         1.58
#> 3     3               101           130                2         2.58
#> 4     4               151           180                3         3.58
#> 5     5               201           231                4         4.6 
#> # ℹ 3 more variables: stance_duration <dbl>, start_frame <int>, end_frame <int>
```

## Force vs time with cycles

``` r

pr_plot_force_time(trial, show_cycles = TRUE)
```

![Force vs time with stance phases
shaded](foot-pressure-analysis_files/figure-html/unnamed-chunk-4-1.png)

## Centre of pressure and rollover

``` r

pr_plot_cop(trial)
```

![COP trajectory over
time](foot-pressure-analysis_files/figure-html/unnamed-chunk-5-1.png)

``` r

pr_plot_cop_butterfly(trial)
```

![COP butterfly across
cycles](foot-pressure-analysis_files/figure-html/unnamed-chunk-6-1.png)

## Regional analysis

``` r

pr_calc_regional(trial)
#> # A tibble: 7 × 6
#>   region           mpp   mvp max_force contact_area pti_mean
#>   <chr>          <dbl> <dbl>     <dbl>        <dbl>    <dbl>
#> 1 heel            219.  15.0      349.           42     40.3
#> 2 midfoot         383.  23.6      382.           57     50.2
#> 3 metatarsal_1    351.  71.8      146.            6    214. 
#> 4 metatarsal_2_3  615. 157.       502.            9    470. 
#> 5 metatarsal_4_5  384.  62.7      210.            9    187. 
#> 6 hallux          372.  73.4      153.            6    216. 
#> 7 lesser_toes     359.  53.1      203.           12    158.
```

## Plantar-pressure reference observations

These source-specific observations are not universal clinical cut-offs.
The synthetic insole example does not establish equivalent acquisition
or patient context. Rows marked withdrawn have no verified numeric
value.

``` r

pr_ref_diabetic_foot()
#> # A tibble: 4 × 11
#>   region      parameter threshold unit  interpretation  source source_url status
#>   <chr>       <chr>         <dbl> <chr> <chr>           <chr>  <chr>      <chr> 
#> 1 forefoot    mpp             700 kPa   Case-control R… Armst… https://p… verif…
#> 2 any plantar pti_mean         NA kPa*s Withdrawn: exa… Casel… NA         withd…
#> 3 forefoot    mpp              NA kPa   Withdrawn: exa… Veves… NA         withd…
#> 4 heel        mpp              NA kPa   Withdrawn: exa… Frykb… NA         withd…
#> # ℹ 3 more variables: species <chr>, gait <chr>, region_scheme <chr>
```

## Composite foot report

[`pr_plot_foot_report()`](https://cttir.github.io/pressR/reference/pr_plot_foot_report.md)
returns four component plots. Display the figures separately to maintain
the legibility of labels and legends at the article width. The HTML/PDF
report from `pr_export_report(trial, path, template = "foot")` uses
these same components.

``` r

panels <- pr_plot_foot_report(trial)
panels[[1]]
```

![Maximum measured value at each insole sensor with the selected region
boundaries.](foot-pressure-analysis_files/figure-html/unnamed-chunk-9-1.png)

``` r

panels[[2]]
```

![Maximum measured values by insole region, with the region names on the
horizontal
axis.](foot-pressure-analysis_files/figure-html/unnamed-chunk-10-1.png)

``` r

panels[[3]]
```

![Total force over time with detected stance intervals
shaded.](foot-pressure-analysis_files/figure-html/unnamed-chunk-11-1.png)

``` r

panels[[4]]
```

![Centre of pressure trajectory in millimetres, coloured by recording
time in
seconds.](foot-pressure-analysis_files/figure-html/unnamed-chunk-12-1.png)
