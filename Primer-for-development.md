Rebuild documentation (`man/*.Rd`, `NAMESPACE`) with roxygen2 using devtools.
```{bash}
R -e 'library(devtools); document()'
```

Rebuild compiled attributes (C++ code) using Rcpp.
```{bash}
R -e 'library(Rcpp); compileAttributes()'
```

Use devtools to install locally and test things before you push!
```{bash}
R -e 'library(devtools); document(); install()'
```