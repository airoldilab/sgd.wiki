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

Build package, e.g., for CRAN
```{bash}
# assuming pwd is in parent directory of sgd/
# don't forget to remove dotfiles, e.g., with `rm -rf .git*`
R CMD build sgd
```

Check package for CRAN submission
```{bash}
R CMD check sgd_0.1.tar.gz
```

Also helpful:
* [Non-ASCII](https://stat.ethz.ch/pipermail/r-help/2010-September/251194.html)