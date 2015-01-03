## Learning Rate

The learning rate is crucial for the convergence and efficiency of first-order SGD.
We are discussing two options:

(1)

 ![equation](http://www.sciweavers.org/tex2img.php?eq=%5Ctheta_n%20%3D%20%5Ctheta_%7Bn-1%7D%20%2B%20%5Calpha_n%20%5Cnabla%20l%28%5Ctheta_%7Bn-1%7D%3B%20y_n%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

 θn = θ_n-1 + α_n \nabla l(θ_n-1; yn)

where α_n is a positive sequence.

(2) 
 θn = θ_n-1 + D_n \nabla l(θ_n-1; yn)

where D_n is a diagonal matrix.

In general, α_n and D_n need too approximate the inverse of n*I(θ*) = n*E(h(θ*' xn) * xn * xn')
and we could obtain those by using cov() function and the observed values.
(Q: I suppose this is what the following experiments refer to?)

However, for the case of GLMs the situation could be a bit easier.
For now I suggest we focus on the more general formulation (2).

What we can do is the following:
For every i=1, 2, ...
+ Initialize  Idiag = Identity(p x p) -- this is a diagonal approximation to the Fisher matrix.
+ Take the gradient  Gi = (y_i - h(xi' θi)) * xi
+ Take the inverse-square of all components Gi <- Gi^2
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
