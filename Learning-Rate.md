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
The defaults are `scale=1`, `γ=1`, `α` is the minimum eigenvalue of the covariance of the data's design matrix, and `c=1` if not averaging, `c=2/3` if averaging.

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
I_hat = I_hat + diag(I_hat_new)
D_n = 1/(I_hat)^(1/2)
```
The observed Fisher information `I_hat` is the sum of two terms: `I_hat` from the previous iteration, and `I_hat_new` which is the score function at the data point in the current iteration outer product-ed with itself, i.e., `\nabla l(θ_{n-1}; yn)*(\nabla l(θ_{n-1}; yn))^T`.