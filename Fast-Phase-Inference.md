Suppose we have a system where the encryption phase angles are $\alpha_l$ where $L>l\ge 0$. If a recipient chooses $\beta_l$ as their decryption phase angles, the signal intensity they will receive is

$$S = s \sum_{k=0}^{L-1} \sum_{l=0}^{L-1} \exp \left(i \left(\alpha_l - \alpha_k - \beta_l + \beta_k\right)\right)$$

where $s$ is the intensity of a single replica. The encryption phase angles can be inferred from a number of measurements by minimising the following target function

$$ \chi^2 = \sum_{n=0}^{N-1} \left[S_n - \sum_{l=0}^{L-1} \sum_{k=0}^{L-1} \exp \left(i \left(\alpha_l - \alpha_k - \beta_{l,n} + \beta_{k,n}\right)\right) \right]^2$$

This function can be minimised using numerical methods, but these approach tends to be computationally intensive. In this entry we present a faster analytic approximation. 

We define two matrices in the following way: $A_{kl} = \exp \left(i \left(\alpha_l - \alpha_k\right)\right)$, $B_{kl,n} = \exp \left(i \left(\beta_{k,n}-\beta_{l,n}\right)\right)$. Re - writing the target function in terms of the new matrices

$$ \chi^2 = \sum_{n=0}^{N-1} \left[S_n - {\rm tr} \left(A B_n\right)\right]^2$$

Note the target function is quadratic in $A$, so the derivative is linear. Unfortunately, the resulting equations are still too complicated, so we take yet another step and define the [vectorise](https://en.wikipedia.org/wiki/Vectorization_(mathematics)) versions of the matrices defined above: $a = {\rm vec} \left(A\right)$, $b_n = {\rm vec} \left(B_n\right)$. Re - writing the target function in terms of these vectors yields

$$ \chi^2 = \sum_{n=0}^{N-1} \left[S_n - a \cdot b_n\right]^2 $$

The minimum can be found by taking the gradient w.r.t $a$ and solving for $a$, which yields

$$ a = \left[\sum_{n=0}^{N-1} b_n \otimes b_n\right]^{-1} \sum_{n=0}^{N-1} S_n b_n$$

where $\otimes$ denotes outer product. Once $a$ is obtained, it can be rearranged to form the matrix $A$, and the angles $\alpha_l$ will be the phase angles of the first column. Note that the matrix $\sum_{n=0}^{N-1} b_n \otimes b_n$ might be singular, which will necessitate the use of pseudo inverse. Doing so will choose an arbitrary gauge.