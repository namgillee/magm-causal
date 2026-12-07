# magm-causal

An R package `magm.causal` for causal structure learning with marginal graphical
models.

## Installation

Run the following in R with the repository directory as the working directory:

```r
# Install devtools once if needed.
install.packages("devtools")

devtools::install()
library(magm.causal)
```

## Development

Run from the repository directory in R:

```r
# Load the working source without installing.
devtools::load_all()

# Build and check the package.
devtools::check(manual = FALSE)

# Create a source archive for distribution.
devtools::build()
```

- `DESCRIPTION`: package metadata and dependencies
- `NAMESPACE`: exported functions and imports
- `R/`: R source files
- `man/`: R documentation
- `tests/`: future tests
- `docs/`, `notebooks/`, `plots/`, `export/`: development materials

## License

Copyright 2026 Namgil Lee @ Kangwon National University
