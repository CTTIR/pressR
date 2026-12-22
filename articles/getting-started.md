# Getting Started with pressR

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

## What pressR does

**pressR** parses, analyses, and visualises pressure distribution data
from capacitive sensor systems. It provides:

- Predefined sensor layouts (in-shoe insoles, pressure platforms, saddle
  mats, seating mats, glove sensors),
- Parsers for ASCII and CSV pressure data files,
- A full analysis pipeline (per-frame metrics, trial summaries, regional
  analysis, gait-cycle detection, saddle-fit checks),
- `ggplot2`-based visualisation and composite reports,
- An interactive Shiny application for data exploration.

## Load a layout

Each trial is linked to a `pr_layout` object that describes the sensor
geometry. For example, a 99-sensor in-shoe pressure insole:

``` r

layout <- pr_layout_insole()
print(layout)
#> 
#> ── pr_layout: insole_standard ──────────────────────────────────────────────────
#> In-shoe pressure insole (99 sensors, standard).
#> • Manufacturer: ""
#> • Model: "insole"
#> • Grid: 18 x 8
#> • Active sensors: 99
#> • Sensor area: 1.5 cm²
#> • Pressure range: 0 - 1200 kPa
#> • Regions: 7
#> Region names: "heel", "midfoot", "metatarsal_1", "metatarsal_2_3",
#> "metatarsal_4_5", "hallux", and "lesser_toes"
```

## Generate a synthetic example trial

[`pr_example_trial()`](https://cttir.github.io/pressR/reference/pr_example_trial.md)
produces realistic synthetic data for each supported application. This
is useful for quick demos, tests, and vignettes.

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

## Visualise

The default plot method draws a maximum-pressure picture (MPP):

``` r

pr_plot_heatmap(trial)
```

![MPP heatmap of the synthetic insole
trial](getting-started_files/figure-html/unnamed-chunk-4-1.png)

Time-domain curves are equally straightforward:

``` r

pr_plot_force_time(trial, show_cycles = TRUE)
```

![Force vs time with gait cycles
shaded](getting-started_files/figure-html/unnamed-chunk-5-1.png)

## Summarise

[`pr_summary()`](https://cttir.github.io/pressR/reference/pr_summary.md)
returns a single-row tibble containing the common biomechanical
parameters:

``` r

pr_summary(trial)
#> # A tibble: 1 × 14
#>     mpp   mvp max_force mean_force max_contact_area mean_contact_area
#>   <dbl> <dbl>     <dbl>      <dbl>            <dbl>             <dbl>
#> 1  615.  47.2     1544.       307.              129              59.9
#> # ℹ 8 more variables: contact_time <dbl>, pti_max <dbl>, pti_mean <dbl>,
#> #   impulse <dbl>, cop_path_length <dbl>, cop_velocity_mean <dbl>,
#> #   cop_range_ap <dbl>, cop_range_ml <dbl>
```

## Regional analysis

With the default region masks of the insole layout, each row corresponds
to one anatomical region:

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

## Export

Results can be exported as CSV:

``` r

tmp <- tempfile(fileext = ".csv")
pr_export_csv(trial, tmp, what = "summary")
```

## Launch the Shiny app

``` r

pr_run_app(trial)
```

The seven tabs cover import, maps, regions, dynamics, temporal analysis,
comparison, and export. Examples are synthetic. Choose masks in Regions
before exporting regional results or a report. An invalid replacement
clears the recording and its derived results; load a valid recording or
example to recover.

HTML reports need `rmarkdown` and Pandoc; PDF additionally needs LaTeX.
Failed exports show an error in the app and do not return a completed
report.

Pressure CSV is a measurement table: it omits the layout, physical
calibration, and typed metadata. Re-import it with the correct layout in
R. For an exact, self-contained roundtrip, use
`pr_write_bundle(trial, new_directory)` and
`pr_read_bundle(new_directory)` instead. Unknown physical quantities
remain unavailable; generic channel-count layout inference is not
evidence of calibration.
