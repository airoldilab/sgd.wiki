## Learning Rate

### Possible Issue
- We are using `eig_gen()` in `RcppArmadillo` to calculate the eigenvalue of the covariance matrix of `X`. This may be very slow when `X` is some high dimension dataset.

### Target
- Benchmark on how long it will take to calculate the covariance matrix and its eigenvalue.