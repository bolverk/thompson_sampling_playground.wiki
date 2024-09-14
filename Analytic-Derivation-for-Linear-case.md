# One Dimensional Case

Given a set of $N$ measurements in the form of $x_n, y_n$ pairs, one can fit a linear relation to these measurements by minimising the following target function

$$ \chi^2 = \sum_{n=0}^{N-1} \frac{\left(y_n-a x_n -b\right)^2}{\sigma^2}$$

where $\sigma$ is the noise amplitude for each measurement. Deriving w.r.t to, and solving for the coefficients yields

$$   a = \frac{\left< y x\right> - \left< y\right> \left< x\right>}{\left< x^2\right> - \left< x\right>^2} $$

$$   b = \frac{\left< y\right> \left< x^2\right> - \left< y x\right> \left< x \right>}{\left< x^2\right> - \left< x\right>^2} $$

The covariance matrix is given by

$$ M_{a,b} = \begin{pmatrix}
\left< x^2 \right> & \left< x\right> \\
\left< x\right> & 1 \\
\end{pmatrix}^{-1} $$

The location of the root is given by $x_0 = -b/a$. The uncertainty in the location of the root is given by

$$ \Delta x_0^2 = g^T M_{a,b} g = \frac{\sigma^2}{N} \left[1 + \frac{\left(\left< x\right> - x_0\right)^2}{\left< x^2\right> - \left< x\right>^2} \right]$$

Thus we find that the uncertainty in the location of the root increases as the mean of the sampling points deviates from the location of the root. This explains why the method of Thompson sampling achieves higher accuracy compared to naive sampling methods.

# Multidimensional case

In the multidimensional case the target function is given by

$$ \chi^2 = \sum_{n=0}^{N-1} \left|\mathbf{y}_n - \mathbf{M} \mathbf{x}_n - \mathbf{b} \right|^2$$

Solving for the parameters yields:

$$ \mathbf{M} = \left[\left<\mathbf{y} \mathbf{x}^t\right> - \left<\mathbf{y}\right> \left<\mathbf{x}^t\right>\right] \left[\left<\mathbf{x} \mathbf{x}^t\right> - \left<\mathbf{x}\right> \left<\mathbf{x}^t\right>\right]^{-1}$$

$$ \mathbf{b} = \left<\mathbf{y}\right> - \left[\left<\mathbf{y} \mathbf{x}^t\right> - \left<\mathbf{y}\right> \left<\mathbf{x}^t\right>\right] \left[\left<\mathbf{x} \mathbf{x}^t\right> - \left<\mathbf{x}\right> \left<\mathbf{x}^t\right>\right]^{-1} \left<\mathbf{x}\right>$$

The root is given by

$$ \mathbf{x}_0 = \left[\left<\mathbf{x} \mathbf{x}^t\right> - \left<\mathbf{x}\right> \left<\mathbf{x}^t\right>\right] \left[\left<\mathbf{y} \mathbf{x}^t\right> - \left<\mathbf{y}\right> \left<\mathbf{x}^t\right>\right]^{-1} \left<\mathbf{y}\right> - \left<\mathbf{x}\right>$$

The error in the location of the root is given by

$$ \Delta x_0^2 = \frac{\sigma^2}{N} {\rm tr} \left(\left(M^{-1}\right)^t M^{-1}\right) \left[1 + {\rm tr} \left(\left[\left<\mathbf{x} \mathbf{x}^t\right> - \left<\mathbf{x}\right> \left<\mathbf{x}^t\right>\right]^{-1} \left(\left<\mathbf{x}\right> - \mathbf{x}_0\right)\left(\left<\mathbf{x}\right> - \mathbf{x}_0\right)^t \right)\right] $$

where $\sigma$ is the uncertainty in the value of a single entry. Again we find that the minimum uncertainty is obtain when the function is sampled close to the root