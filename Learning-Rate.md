The learning rate is crucial for the convergence and efficiency of stochastic gradient descent. There are two types of solutions:
```
(1) θ_n = θ_{n-1} + α_n \nabla l(θ_{n-1}; yn)
```
where `α_n` is a scalar.
```
(2) θ_n = θ_{n-1} + D_n \nabla l(θ_{n-1}; yn)
```
where `D_n` is a matrix.

By the theory from truncating the Taylor expansion at second-order (Newton's method), and also
natural gradients (Amari, 1998), `α_n` and `D_n` should approximate the inverse of the Fisher information at the current iterate `θ_{n-1}`:
```
I(θ_{n-1})^{-1} = E[\nabla l(θ_{n-1}; yn)*(\nabla l(θ_{n-1}; yn))^T]^{-1}
```

## Implemented learning rates
### one-dim
We adopt the generalized formulation mentioned in Xu (2011) with scalar hyperparameters `γ`, `α`, `c`, `scale`:
```
α_n = scale * γ/(1 + αγn)^(-c)
```
The defaults are `scale=1`, `γ=1`, `α` is the minimum eigenvalue of the covariance of the data's design matrix, and `c=2/3`.

### one-dim-eigen
We build a one-parameter matrix approximation to the Fisher information based on an upper bound of the minimum eigenvalue of the observed Fisher information:
```
D_n = I * 1/(λ_min * n)
```
where `I` is the `d`-by-`d` identity matrix and `d` the number of features. `λ_min` is bounded by (and thus substituted by) the basic expression
```
λ_min ≤ trace(I_hat)/d
```
where the observed Fisher information `I_hat` is calculated by evaluating the score function at the data point in the current iteration, and taking the outer product with itself: `\nabla l(θ_{n-1}; yn)*(\nabla l(θ_{n-1}; yn))^T`.

### d-dim
We build a `d`-parameter (diagonal) matrix approximation to the Fisher information based on the diagonal of the observed Fisher information:
```
D_n = 1/diag(I_hat)
```
`diag()` means the matrix using only the diagonal entries, and the observed Fisher information `I_hat` is calculated by evaluating the score function at the data point in the current iteration, and taking the outer product with itself: `\nabla l(θ_{n-1}; yn)*(\nabla l(θ_{n-1}; yn))^T`.

### adagrad
We follow Duchi et al. (2011).
```
D_n = 1/(I_hat_old + diag(I_hat_new))^(1/2)
```
The observed Fisher information `I_hat` is the sum of two terms: `I_hat_old` from the previous iteration, and `I_hat_new` which is the same `I_hat` in `d-dim`. That is, it is the score function at the data point in the current iteration outer product-ed with itself, i.e., `\nabla l(θ_{n-1}; yn)*(\nabla l(θ_{n-1}; yn))^T`.

## Miscellaneous
### GLMs
we could obtain the approximations by using `cov()` function and
the observed values. For the case of GLMs the situation could be a bit easier.
For now I suggest we focus on the more general formulation (2).

What we can do is the following:
For every i=1, 2, ...
+ Initialize  Idiag = Identity(p x p) -- this is a diagonal approximation to the Fisher matrix.
+ Take the gradient  Gi = (y_i - h(xi' θi)) * xi
+ Take the square of all components Gi <- Gi^2
+ Idiag <- Idiag + diag(Gi)  -- sum only in the diagonal.
+ Compute the inverse Idiag.inv = 1/ Idiag -- this is easy because the matrix is diagonal.
+ Compute the update 
    θn = θ_n-1 + Idiag.inv \nabla l(θ_n-1; yn)

This update should be easy because the matrix is diagonal and so the we simply
multiply two vectors element-wise.

### Possible Solution
#### 1. Use Arma
- Get covariance matrix by arma::cov(X).
  - p=100, n=100000, cov() takes 0.53s.
  - p=1000, n = 100000, cov() takes 13s. Complexity: O(p^2)
  - p = 100, n = 500000, cov() takes 2.7s. Complexity: O(n)
  - Hence, Complexity: O(np^2)
- Get eigen values by arma::eig_gen().  
  - p=1000, eig_gen() takes 10s. Complexity: O(n^2.8)