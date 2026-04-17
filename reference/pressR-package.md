# pressR: Pressure Distribution Analysis for Capacitive Sensor Systems

Parse, analyze, and visualize pressure distribution data from capacitive
sensor systems including novel emed, pedar, and pliance platforms.
Provides predefined sensor coordinate layouts for in-shoe pressure
measurement, saddle pressure mapping (equine and bicycle), seating
assessment, and barefoot pedography.

## Package disclaimer

`pressR` is not affiliated with novel GmbH. Product names (emed, pedar,
pliance, loadsol) are trademarks of novel GmbH, used here for
identification purposes only.

## Main function families

- Parsers:
  [`pr_read_ascii()`](https://r-heller.github.io/pressR/reference/pr_read_ascii.md),
  [`pr_read_csv()`](https://r-heller.github.io/pressR/reference/pr_read_csv.md),
  [`pr_read_auto()`](https://r-heller.github.io/pressR/reference/pr_read_auto.md)

- Layouts:
  [`pr_layout()`](https://r-heller.github.io/pressR/reference/pr_layout.md),
  [`pr_layout_pedar()`](https://r-heller.github.io/pressR/reference/pr_layout_pedar.md),
  [`pr_layout_saddle()`](https://r-heller.github.io/pressR/reference/pr_layout_saddle.md),
  ...

- Analysis:
  [`pr_summary()`](https://r-heller.github.io/pressR/reference/pr_summary.md),
  [`pr_calc_cop()`](https://r-heller.github.io/pressR/reference/pr_calc_cop.md),
  [`pr_calc_regional()`](https://r-heller.github.io/pressR/reference/pr_calc_regional.md)

- Visualization:
  [`pr_plot_heatmap()`](https://r-heller.github.io/pressR/reference/pr_plot_heatmap.md),
  [`pr_plot_force_time()`](https://r-heller.github.io/pressR/reference/pr_plot_force_time.md)

- Shiny app:
  [`pr_run_app()`](https://r-heller.github.io/pressR/reference/pr_run_app.md)

## See also

Useful links:

- <https://github.com/r-heller/pressR>

- <https://r-heller.github.io/pressR/>

- Report bugs at <https://github.com/r-heller/pressR/issues>

## Author

**Maintainer**: Raban Heller <raban.heller@charite.de>
()
