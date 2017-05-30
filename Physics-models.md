# Physics models
2dads solves the following set of coupled partial differential equations

![f1]

![f2]

![f3]

with ![f4] and ![f5]

L denotes a linear operator, is definition defines the physics models defined by 2dads.


## Hasegawa-Wakatani equations

## 2d cold interchange model, linearized
Interchange turbulence with constant temperature and small density fluctuations.
Do not take the logarithm of the density

![f6]

![f7]

Configuration:
* rhs_theta: "rhs_theta_lin". Parameters:
    * 0: Diffusion coefficient for theta
* rhs_omega: "rhs_omega_ic". Parameters:
    * 0: Diffusion coefficient for omega
    * 1: kappa
* rhs_tau: "rhs_tau_null". Parameters:
    * 0: Diffusion coefficient for tau

## 2d hot interchange model

![f6]

![f8]

![f9]

Configuration:
* rhs_theta: "rhs_theta_lin"
* rhs_omega: "rhs_omega_ic"
* rhs_tau: "rhs_tau_lin"


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\partial}{\partial\ t}\theta=\left\{\theta,\ \phi\right}%2B\mathcal{L}_\theta\left(\theta,\tau,\phi\right)

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\partial}{\partial\ t}\Omega=\left\{\Omega,\ \phi\right}%2B\mathcal{L}_\Omega\left(\theta,\tau,\phi\right)

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{\partial}{\partial\ t}\tau=\left\{\tau,\ \phi\right}%2B\mathcal{L}_\tau\left(\tau,\theta,\phi\right)

[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\Omega=\nabla_\perp^2\phi

[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\left{f,g\right}=\partial\_x(f\partial\_y\ g)\ -\ \partial\_y(f\partial_x\ g)

[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\mathcal{L}_\theta=0
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\mathcal{L}_\Omega=-\kappa\frac{\partial\theta}{\partial\ y}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\mathcal{L}_\Omega=-\frac{\partial(\theta\tau)}{\partial\ y}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\mathcal{L}_\tau=0