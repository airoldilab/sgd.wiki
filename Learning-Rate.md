## Learning Rate

The learning rate is crucial for the convergence and efficiency of first-order SGD.
We are discussing the following setup

<< \theta_n = \theta_{n-1} + a_n \nabla \ell(\theta_{n-1}; y_n) >>

### Possible Solution
#### 1. Use Arma
- Get covariance matrix by arma::cov(X).
  - p=100, n=100000, cov() takes 0.53s.
  - p=1000, n = 100000, cov() takes 13s. Complexity: O(p^2)
  - p = 100, n = 500000, cov() takes 2.7s. Complexity: O(n)
  - Hence, Complexity: O(np^2)
- Get eigen values by arma::eig_gen().  
  - p=1000, eig_gen() takes 10s. Complexity: O(n^2.8)  

