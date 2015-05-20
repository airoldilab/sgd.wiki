The learning rate is crucial for the convergence and efficiency of stochastic gradient descent. There are two types of solutions:
```
(1) θ_n = θ_{n-1} + α_n ∇l(θ_{n-1}; yn)
```
where `α_n` is a scalar.
```
(2) θ_n = θ_{n-1} + D_n ∇l(θ_{n-1}; yn)
```
where `D_n` is a matrix.

By the theory from truncating the Taylor expansion at second-order (Newton's method), and also
natural gradients (Amari, 1998), `α_n` and `D_n` should approximate the inverse of the Fisher information at the current iterate `θ_{n-1}`:
```
I(θ_{n-1})^{-1} = E[∇l(θ_{n-1}; yn)*(∇l(θ_{n-1}; yn))^T]^{-1}
```

## Implemented learning rates
### one-dim
We adopt the generalized formulation mentioned in Xu (2011) with scalar hyperparameters `γ`, `α`, `c`, `scale`:
```
α_n = scale * γ/(1 + αγn)^(-c)
```
The defaults are `scale=1`, `γ=1`, `α` is the minimum eigenvalue of the covariance of the data's design matrix, and `c=1` if not averaging, `c=2/3` if averaging.

### one-dim-eigen
We build a scalar approximation to the Fisher information based on an upper bound of the minimum eigenvalue of the observed Fisher information:
```
α_n = 1/(λ_min * n)
```
`λ_min` is bounded by (and thus substituted by) the basic expression
```
λ_min ≤ trace(I_hat)/d
```
where the observed Fisher information `I_hat` is calculated by evaluating the score function at the data point in the current iteration, and taking the outer product with itself: `∇l(θ_{n-1}; yn)*(∇l(θ_{n-1}; yn))^T`.

### d-dim
We build a `d`-parameter (diagonal) matrix approximation to the Fisher information based on the diagonal of the observed Fisher information:
```
D_n = 1/diag(I_hat)
```
`diag()` means the matrix using only the diagonal entries, and the observed Fisher information `I_hat` is calculated by evaluating the score function at the data point in the current iteration, and taking the outer product with itself: `∇l(θ_{n-1}; yn)*(∇l(θ_{n-1}; yn))^T`.

### adagrad
We follow Duchi et al. (2011). The idea is to perform a diagonal approximation to the inverse Fisher information based on running sums of previous iterations' approximations.
```
I_hat = I_hat + diag(I_hat_new)
D_n = 1/(I_hat)^(1/2)
```
The observed Fisher information `I_hat` is the sum of two terms: `I_hat` from the previous iteration, and `I_hat_new` which is the score function at the data point in the current iteration outer product-ed with itself, i.e., `∇l(θ_{n-1}; yn)*(∇l(θ_{n-1}; yn))^T`.

### rmsprop
We follow Tieleman and Hinton (2012). The idea is to normalize the stochastic gradient based on gradient history, whereas otherwise too noisy gradients could lead to taking large steps in the wrong direction.
```
g_new = ∇l(θ_{n-1}; yn)
g_hist = γ * g_hist + (1 - γ) * g_new^2
D_n = α/(g_hist + ε)^(1/2)
```
The defaults are a step size `α=1`, decay rate `γ=0.9` which determines how much to weight previous information, and a smoothing value for numerical convention `ε=1e-6`.

### momentum
We follow Sutskever (2012, Section 7.2) which is a expository description of momentum from Nesterov's accelerated gradient (1983).
```
v_n = μ v_{n-1} - α_n ∇l(θ_{n-1} + μv_{n-1}; yn)
θ_n = θ_{n-1} + v_n
```
Note that there is a more classical method also known as momentum, whose only difference from Nesterov's accelerated gradient is that one evaluates the gradient at `θ_{n-1}` instead of `θ_{n-1} + μv_{n-1}`. Classical momentum is not used in practice anymore as NAG almost always performs better. The intuition is that NAG performs a partial update first which is similar to `θ_n`, allowing NAG to change its velocity more quickly and responsively.

### adam
We follow Kingma and Ba (2015). The idea is to combine elements of diagonal scaling from Adagrad and momentum from rmsprop.

### k-fac
We follow Martens and Grosse (2015). The idea is to efficiently approximate the inverse Fisher information based on block diagonals.

## Recommended resources
* [Advances in optimizing Recurrent Networks](http://arxiv.org/abs/1212.0901v2) by Yoshua Bengio, Nicolas Boulanger-Lewandowski, and Razvan Pascanu. 2012.
* [Course notes for Stanford's CS231n Convolutional Neural Networks for Visual Recognition](http://cs231n.github.io/neural-networks-3/) by Andrej Karpathy. 2015.