# Linear Stability Analysis for Stratified Shear flows

This work primarily is based on Smyth \& Carpenter 2019: Instability in Geophysical Flows, with other contributions noted throughout. Equation numbers match those in Smyth \& Carpenter.

Probably something to go here about stability analysis

## Getting Perturbation equations of motion:
First off, we want to get equations of motion in terms of perturbations. 
We start with the Navier-Stokes equation for momentum:

$$\rho\left[\frac{D\tilde{u}}{Dt} - \tilde{u}\times f\hat{e}^z \right] = -\tilde{\nabla}p - \rho g \hat{e}^z + \mu \nabla^2\tilde{u}$$

(1.16)

$f$ is linked to rotation, $\hat{e}$ is the unit vector. And Density conservation:

Assuming incompressible flow, $\tilde{\nabla}\cdot\tilde{u} = 0$ (1.17), and the Boussinesq approximation, and no rotation:

$$\frac{D\tilde{u}}{Dt} = -\frac{p}{\rho_0}\tilde{\nabla} + b\hat{e}^z + \nu\nabla^2\tilde{u}$$ 

(1.19)

$b$ is buoyancy, $-g \frac{\rho}{\rho_0}$. And we have density conservation:

$$\frac{Db}{Dt} = \kappa\nabla^2b$$

We now split the flow into mean field (capitalised) and perturbations (with ' ), (1.17) becomes:

$$\tilde{\nabla}\cdot\tilde{u'} = 0$$

(2.11)

$$\frac{Db}{Dt} = \kappa\nabla^2b$$ 
$$\left(\frac{\partial}{\partial t} +\epsilon \tilde{u}'\cdot\tilde{\nabla}\right)\left(B(z) + \epsilon b' \right) = \kappa\frac{d^2B}{dz} + \epsilon\kappa\nabla^2b'$$
$$\frac{\partial B}{\partial t} + \epsilon\tilde{u'} \cdot\nabla B(z) + \epsilon \frac{\nabla b'}{\nabla t} + \epsilon^2\tilde{u'}\cdot\nabla b'$$

The first term on each side is 0, and the final $\epsilon^2$ term is very small so can be ignored, and an $\epsilon$ on each side cancel out. Giving:

$$\kappa\nabla^2b' = \left(\frac{\partial b'}{\partial t} + w'\frac{dB}{dz}\right) $$

(2.12)

For velocity we get to: 

$$\frac{\partial \tilde{u'}}{\partial t} = - \nabla^2 \frac{p'}{\rho_0} + b'\hat{e}^{(z)} + \nu \nabla^2\tilde{u'}$$

(2.14)

A bit more manipulation and we get to...:

$$\frac{\partial}{\partial t} \nabla^2 w' = \nabla_H^2 b' + \nu \nabla^4w'$$

(2.17)

$$\frac{\partial}{\partial t} b' = -B_z w' + \kappa \nabla^2b'$$

(2.18)

We'll see other similar equations for some different systems going forward, they are each fully derived in Smyth \& Carpenter 2019, but here I'm just going to focus on the fact we've identified a familiar equation that has tweaks between flow types. 

## Normal Modes

We can define normal mode solutions (also known as plane-wave) for the flow structure from a given function (here we choose $w$):

$$ W(\tilde{x}, t) = \hat{w}e^{i\left(kx + ly + mz - \omega t\right)}$$

(2.20)

Where $[k, l, m] = \tilde{k}$ the wave vector, and $K = |\tilde{k}|$, $\hat{w}$ is the complex constant amplitude, $w' = \mathbb{R}(w)$, and $\omega$ is the complex frequency [$s^{-1}$]. 
This is all saying that perturbations of the function ($\mathbb{R}(w)$) are of a wave form, and since equations are linear, they can be superposed - using Fourier analysis, any perturbation can be a sum of (2.20). 

> [!NOTE]
> A few more identities:
> 
> $\sigma = -ikc$ or $c = i\sigma/k$
>
> $\omega = i\sigma$ and $e^{-i\omega t} = e^{\sigma t}$
> 
Now if we have a 2 dimensional flow:

$$ W(\tilde{x}, t) = \hat{w}(z)e^{i\left(kx + ly - \omega t\right)} $$

(3.14)

or 

$$ W(\tilde{x}, t) = \hat{w}(z)e^{ik\left(x - c t\right)+ily} $$



### Growth, waves and instability - behaviour of $\omega$
$\sigma$ is the exponential growth rate, and is linked to propagation speed. $\omega = \omega_r + i\omega_i$. 

> [!NOTE]
> If $\sigma_r >0$, the mode is unstable:
> 
>   If $\sigma_r > 0$ and $\omega_i = 0$, the instability is stationary ($c_r = 0$)
> 
>   If $\sigma_r > 0$ and $\omega_i \neq 0$, the instability is oscillatory ($c \neq 0$)
> 
> If $\sigma_r = 0$ and $\sigma_i \neq 0$ we get a wave that doesn't grow (amplitude doesn't change)
> 


### Physical meaning of these solutions
We'll go into how these solutions are obtained shortly, but first its worth explaining what they mean. The following is broadly based on [reconstruct_fields.m](https://github.com/HartharnSam/stratified-shear-stabilities/blob/main/reconstruct_fields). We get a field $F$ that is such that:
$ F_{mean} + F' = F$, where F' is the expanded eigenfunction $\hat{F}$ (see 3.14). 

## A quick note on cyclical instability:
A lot of instabilities induce a negative feedback, the transition to turbulence increases mixing, 

