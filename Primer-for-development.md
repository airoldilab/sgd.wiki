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
# Remove dotfiles in sgd/ directory, e.g.,
rm -rf .git*
# Run the following in the parent directory of sgd/
R CMD build sgd
```

Check package for CRAN submission
```{bash}
R CMD check --as-cran sgd_0.1.tar.gz
```

[Submit to CRAN.](https://cran.r-project.org/submit.html)

Also helpful:
* [Non-ASCII](https://stat.ethz.ch/pipermail/r-help/2010-September/251194.html)
* [Including static PDF vignettes](https://cran.r-project.org/web/packages/R.rsp/vignettes/R_packages-Static_PDF_and_HTML_vignettes.pdf)