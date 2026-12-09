# magm-causal

An R package for causal structure learning with marginal graphical models.

## Installation

Run from the repository root:

```r
install.packages("devtools") # Once, if needed.
devtools::install(dependencies = TRUE)
library(magm.causal)
```

Includes R Markdown dependencies. Open an `.Rmd` file in RStudio and click **Knit**.

## Development

```r
devtools::load_all()
devtools::check(manual = FALSE)
devtools::build()
```

## License

Apache-2.0. Copyright 2026 Namgil Lee, Kangwon National University.
