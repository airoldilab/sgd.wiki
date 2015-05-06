Rebuild documentation with roxygen2 using devtools.
```{bash}
R -e 'library(devtools); document()'
```

Rebuild compiled attributions using Rcpp.
```{bash}
R -e 'library(Rcpp); compileAttributes()'
```

Use devtools to install locally.
```{bash}
R -e 'library(devtools); document(); install()'
```