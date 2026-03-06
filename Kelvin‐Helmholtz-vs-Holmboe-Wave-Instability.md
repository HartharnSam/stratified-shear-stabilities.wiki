# The Holmboe Wave Instability (HWI)
In HWI, we see fluid wisped away from the stratified interface. It is described as a continuous ``slow burn'' instability:


https://github.com/user-attachments/assets/aa1e9ae2-8f18-490c-ab5c-f663eb9b728f

***

# Kelvin-Helmholtz Instability (KHI)
The more familiar KHI sees the entire stratified layer overturn under the influence of shear, and is ``flaring'' and episodic.

https://github.com/user-attachments/assets/e0a322f1-4ff3-440a-8226-0e3726dd11ec

*** 

# Mechanisms
<img max-width="1204" max-height="715" alt="ShearSchematics" src="https://github.com/user-attachments/assets/61dbd5ee-b570-4007-ba6f-117045ead93f" />


<summary>
    Simulation setup
</summary>
<details>
Simple shear simulation setups on this page are initialised with a tanh profile in both horizontal velocity and density. Key parameters are below, with total domain depth H, depths of shear and stratified layers $z_u$ and $z_{\rho}$ respectively, and layer thicknesses $h_u$ and $h_{\rho}$ and differences $\delta u$ and $\delta\rho$. Depths all in m, speeds m/s, densities in kg/ $m^3$. Physical constants are $g = 9.81$, viscosity = $10^{-6}$, diffusivity = $1.43x10^{-7}$. 

|              | HWI  | KHI    |
|--------------|------|--------|
| H            | 0.3  | 0.3    |
| $z_u$        | 0.15 | 0.15   |
| $z_{\rho}$   | 0.15 | 0.15   |
| $h_u$        | 0.15 | 0.02   |
| $h_{\rho}$    | 0.02 | 0.02   |
| $\delta u$   | 0.5  | 0.0345 |
| $\delta\rho$ | 10   | 10     |
</details>

<summary>
 Diagnosing the mode
</summary>
<details>

### Eigenfunctions from Linear Stability Analysis

Following the method of [Zhu et al., 2024](https://doi.org/10.1017/jfm.2024.96), there are structural differences in the eigenfunctions of different unstable modes (upper plots show density eigenfunctions, lower plots showing horizontal velocity eigenfunctions):
<img max-width="1920" max-height="550" alt="ExampleEigenFunctions" src="https://github.com/user-attachments/assets/07f0035e-cc16-42f9-bcfa-702b586ad635" >

</details>