# General Case

Suppose we want to fit $N$ measurements $\mathbf{y}_n$ where $N>n \ge 0$ to an ansatz of the form $f \left(\mathbf{x}_n, \mathbf{c}\right)$ where $\mathbf{x}_n$ are controlled quantities and $\mathbf{c}$ are the parameters we want to fit. We therefore assume that $\mathbf{y}_n = f \left(\mathbf{x}_n, \tilde{\mathbf{c}}\right) + \Delta \mathbf{y}_n$ where $\tilde{\mathbf{c}}$ are the true values of the parameters and $\Delta y_n$ are the random errors. Parameters can be calibrated by minimising the following target functions

$$\chi^2 = \sum_{n=0}^{N-1} \left[\Delta \mathbf{y}_n + f\left(\mathbf{x}_n,\tilde{\mathbf{c}}\right) - f\left(\mathbf{x}_n,\mathbf{c}\right) \right]^2$$

We are interested in the regime where the errors are small and the inferred parameters are close to the real ones. In this case, we can simplify the expression by using Taylor expansion

$$\chi^2 \approx \sum_{n=0}^{N-1} \left[\Delta \mathbf{y}_n - \mathbf{J}_n \Delta \mathbf{c} \right]^2$$

where $\Delta \mathbf{c} = \mathbf{c} - \tilde{\mathbf{c}}$ and $\mathbf{J}_n = \nabla_c f\left(\mathbf{x}_n,\tilde{\mathbf{c}}\right)$ is the Jacobian matrix. Minimum is attained at

$$\Delta \mathbf{c} = \mathbf{M}^{-1} \mathbf{v}$$

$$\mathbf{M} = \sum_{n=0}^{N-1} \mathbf{J}_n^T \mathbf{J}_n$$

$$\mathbf{v} = \sum_{n=0}^{N-1} \mathbf{J}_n^T \Delta \mathbf{y}_n$$

The magnitude of the error in the the parameters is

$$ \Delta c^2 = \sigma_y^2 / G$$

where $\sigma_y$ is the noise amplitude and $G = \sum_{n=0}^{N-1} {\rm tr} \left(\mathbf{J}_n^T \mathbf{J}_n\right)$ is the sum of the Frobenius norm of the Jacobians. Hence we find that to minimise the error we need to maximise the entries of the Jacobian matrix

# Phase Alignment

## One Dimensional

In this case $f = \left(1+\cos \left(\alpha - \beta\right)\right)^2 + \sin \left(\alpha - \beta\right)^2 = 2 + 2 \cos \left(\alpha-\beta\right)$. The gradient is given by $\left. \frac{df}{d\alpha} \right|_{\alpha=\tilde{\alpha}} = -2 \sin(\tilde{\alpha} - \beta)$. Maximum gradient is therefore attained when $\tilde{\alpha} - \beta = \pm \pi / 2$. In other words, the optimal sampling points are perpendicular to the line connecting the extrema.

The sum of the Frobenius norms of the gradients is given by

$$ G = \sum_{n=0}^{N-1} \sin^2 \left(\tilde{\alpha}-\beta_n\right) $$

In the optimal case $\beta_n = \tilde{\alpha} + \pi/2$ we get

$$ G_o = \sum_{n=0}^{N-1} 1 = N$$

For comparison, if the angles are sampled uniformly around the unit circle, i.e. $\beta_n = 2 \pi n / N - \alpha_0$ we get

$$G_u = \sum_{n=0}^{N-1} \sin^2 \left(2 \pi n/N\right) = N/2$$

Hence the optimal strategy reduces the variances by a factor of 2 compared with the uniform sampling strategy, and this translate to a factor of $\sqrt{2}$ in the angle uncertainty.

## Multi - Dimensional

In this case

$$ f \left(\vec{\alpha}, \vec{\beta} \right) = \sum_{l=0}^{L-1} \sum_{k=0}^{L-1} \cos \left(\alpha_l - \alpha_k - \beta_l + \beta_k\right)$$

The gradient is given by

$$ \frac{\partial f}{\partial \alpha_m} = \sum_{l=0}^{L-1} \sin \left(\alpha_m - \alpha_l - \beta_m + \beta_l\right) $$

The gradient RMS is given by

$$ G = \sum_{m=0}^{L-1} \left(\frac{\partial f}{\partial \alpha_m}\right)^2 = $$

$$ = \sum_{l=0}^{L-1} \sin^2 \left(\Delta \beta_l\right) \left[\sum_{l=0}^{L-1} \cos \left(\Delta \beta_l\right)\right]^2 $$

$$ + \sum_{l=0}^{L-1} \cos^2 \left(\Delta \beta_l\right) \left[\sum_{l=0}^{L-1} \sin \left(\Delta \beta_l\right)\right]^2 $$

$$ -\sum_{l=0}^{L-1} \sin \left(2\left(\Delta \beta_l\right)\right) \sum_{l=0}^{L-1} \sin \left(\Delta \beta_l\right) \sum_{l=0}^{L-1} \cos \left(\Delta  \beta_l\right)$$

where $\Delta \beta_l = \beta_l - \alpha_l$. Maximal gradient is attained when the half of $\Delta \beta$ 0 while the remaining half are $\pi/2$. In this case $G_o = L^3$ while random or uniform sampling yields $G_u = 2 L \left(L-1\right)$. That means that asymptotically, optimal sampling reduces the errors by a factor of $L/2$ compared with random sampling.