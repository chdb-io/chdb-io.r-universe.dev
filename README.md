# chdb-io R-universe

The registry of [chdb-io.r-universe.dev](https://chdb-io.r-universe.dev). R-universe builds the
packages listed in `packages.json` from their repositories, and serves them as a CRAN-like
repository.

```r
install.packages("chdb", repos = c("https://chdb-io.r-universe.dev", "https://cloud.r-project.org"))
```
