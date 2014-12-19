## Learning Rate

### Possible Solution
- Get covariance matrix by arma::cov(X). Get eigen values by arma::eig_gen().  
  p=1000, eig_gen() takes 10s. Complexity: O(n^2.8)

