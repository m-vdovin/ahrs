# Sensor errors

$\delta S=S^*-S\Rightarrow S=S^*-\delta S$, $\delta S=\rho_V\cdot S+\tau_S\doteq\rho_S\cdot S^*+\tau_S$<br>
($S^*=S+\delta S=S+\rho_S\cdot S+\tau_S=(1+\rho_S)\cdot S+\tau_S\Rightarrow\rho_S\cdot S^*+\tau_S=\rho_S\cdot S+\textcolor{red}{\rho_S^2\cdot S}+\textcolor{red}{\rho_S\cdot\tau_S}+\tau_S\doteq\rho_S\cdot S+\tau_S$)

$\psi=(1-\rho_\psi)\cdot \psi^*-\tau_\psi+\nu_\psi$,<br>
$V=(1-\rho_V)\cdot V^*-\tau_V+\nu_V$;
- $\psi^*$ – WAS (wheel angle sensor) measurement (front wheel),
- $V^*$ – SpS (ground speed sensor) measurement (rear wheel),
- $\rho$ – scale factor,
- $\tau$ – bias,
- $\nu$ – noise ($\nu\in\mathcal{N}(0,\sigma)$)

# Land vehicle kinetics (relate to rear wheel)

$
\begin{aligned}
V_N&=V\cdot\cos\Psi \\ &=((1-\rho_V)\cdot V^*-\tau_V+\nu_V)\cdot\cos\Psi, \\
V_E&=((1-\rho_V)\cdot V^*-\tau_V+\nu_V)\cdot\sin\Psi, \\
\dot\Psi&=\dfrac{(1-\rho_V)\cdot V^*-\tau_V+\nu_V}{L}\cdot\tan((1-\rho_\psi)\cdot \psi^*-\tau_\psi+\nu_\psi);
\end{aligned}
$
- $V_N, V_E$ – projections of the ground speed onto the North and East respectively,
- $\Psi$ – heading, 
- $L$ – wheelbase

# State vector and dynamics system (direct approach case)

$
\begin{array}{l}
\dot\varphi=\dfrac{V_N}{r_\varphi+h}\approx\dfrac{V_N}{r_1}, \\
\dot\lambda=\dfrac{V_E}{(r_\lambda+h)\cdot\cos\varphi}\approx\dfrac{V_E}{r_1\cdot\cos\varphi};
\end{array}
$

$r_\varphi=\dfrac{a\cdot(1-e^2)}{(1-e^2\cdot\sin^2\varphi)^{3/2}}$, $r_\lambda=\dfrac{a}{(1-e^2\cdot\sin^2\varphi)^{1/2}}$;
- $\varphi$ – geodesic latitude,
- $\lambda$ – longitude,
- $a$ – equatorial radius of the Earth,
- $e$ – eccentricity,
- $r_1$ – WGS-84 ellipsoid, Mean radius of semi-axes = 6371008.7714

$
\begin{aligned}
\varphi_k&=\varphi_{k-1}+\dfrac{V_{N,k-1}}{r_1}\cdot T_s, \\
\lambda_k&=\lambda_{k-1}+\dfrac{V_{E,k-1}}{r_1\cdot\cos\varphi_{k-1}}\cdot T_s, \\
V_{N,k}&=V_{N,k-1}+((1-\rho_V)\cdot\Delta V_k^*-\tau_V+\nu_V)\cdot\cos\Psi_{k-1}-((1-\rho_V)\cdot V_{k-1}^*-\tau_V+\nu_V)\cdot\dot\Psi_{k-1}\cdot\sin\Psi_{k-1}\cdot T_s, \\
V_{E,k}&=V_{E,k-1}+((1-\rho_V)\cdot\Delta V_k^*-\tau_V+\nu_V)\cdot\sin\Psi_{k-1}+((1-\rho_V)\cdot V_{k-1}^*-\tau_V+\nu_V)\cdot\dot\Psi_{k-1}\cdot\cos\Psi_{k-1}\cdot T_s, \\
\Psi_k&=\Psi_{k-1}+\dot\Psi_{k-1}\cdot T_s, \\
\rho_{\psi,k}&=\rho_{\psi,k-1}\equiv\rho_\psi, \\
\tau_{\psi,k}&=\tau_{\psi,k-1}\equiv\tau_\psi, \\
\rho_{V,k}&=\rho_{V,k-1}\equiv\rho_V, \\
\tau_{V,k}&=\tau_{V,k-1}\equiv\tau_V;
\end{aligned}
$
- $T_s$ – time step,
- $\Delta V_k^*=V_k^*-V_{k-1}^*$,
- $\dot\Psi_{k-1}=\dfrac{(1-\rho_V)\cdot V_{k-1}^*-\tau_V+\nu_V}{L}\cdot\tan((1-\rho_\psi)\cdot\psi_{k-1}^*-\tau_\psi+\nu_\psi)$,
- $\rho_\psi,\tau_\psi,\rho_V,\tau_V$ – constants

## In matrix form

$$
\boldsymbol{x}=
\begin{bmatrix}
\varphi \\
\lambda \\
V_N \\
V_E \\
\Psi \\
\rho_\psi \\
\tau_\psi \\
\rho_V \\
\tau_V
\end{bmatrix},\quad
\boldsymbol{x}_k=\boldsymbol{f}(\boldsymbol{x}_{k-1}),\qquad
\boldsymbol{A}=\left.\dfrac{\partial\boldsymbol{f}}{\partial\boldsymbol{x}}\right|_{\boldsymbol{x}=\boldsymbol{x}_{k-1},\boldsymbol{\nu}=\boldsymbol{0}}=
\begin{bmatrix}
1 & 0 & a_{13} & 0 & 0 & 0 & 0 & 0 & 0 \\
a_{21} & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & a_{35} & a_{36} & a_{37} & a_{38} & a_{39} \\
0 & 0 & 0 & 1 & a_{45} & a_{46} & a_{47} & a_{48} & a_{49} \\
0 & 0 & 0 & 0 & 1 & a_{56} & a_{57} & a_{58} & a_{59} \\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1
\end{bmatrix}
$$

$\psi_{k-1}=(1-\rho_\psi)\cdot\psi_{k-1}^*-\tau_\psi$,<br>
$V_{k-1}=(1-\rho_V)\cdot V_{k-1}^*-\tau_V$,<br>
$\dot\Psi_{k-1}=V_{k-1}\cdot\tan\psi_{k-1}/L$,<br>
$\varepsilon_{k-1}=\dot\Psi_{k-1}^2\cdot L+V_{k-1}^2/L$,<br>
$\Delta V_{k-1}=(1-\rho_V)\cdot\Delta V_{k-1}^*-\tau_V$;

$a_{13}=T_s/r_1$;

$a_{21}=V_{E,k-1}\cdot\tan\varphi_{k-1}\cdot a_{24}$,<br>
$a_{24}=a_{13}/\cos\varphi_{k-1}$;

$a_{35}=-\Delta V_k\cdot\sin\Psi_{k-1}-V_{k-1}\cdot\dot\Psi_{k-1}\cdot\cos\Psi_{k-1}\cdot T_s$,<br>
$a_{36}=a_{37}\cdot\psi_{k-1}^*$,<br>
$a_{37}=\varepsilon_{k-1}\cdot\sin\Psi_{k-1}\cdot T_s$,<br>
$a_{38}=-\Delta V_k^*\cdot\cos\Psi_{k-1}+2\cdot V_{k-1}^*\cdot\dot\Psi_{k-1}\cdot\sin\Psi_{k-1}\cdot T_s$,<br>
$a_{39}=-\cos\Psi_{k-1}+2\cdot\dot\Psi_{k-1}\cdot\sin\Psi_{k-1}\cdot T_s$;

$a_{45}=\Delta V_{k-1}\cdot\cos\Psi_{k-1}-V_{k-1}\cdot\dot\Psi_{k-1}\cdot\sin\Psi_{k-1}\cdot T_s$,<br>
$a_{46}=a_{47}\cdot\psi_{k-1}^*$,<br>
$a_{47}=-\varepsilon_{k-1}\cdot\cos\Psi_{k-1}\cdot T_s$,<br>
$a_{48}=-\Delta V_k^*\cdot\sin\Psi_{k-1}-2\cdot V_{k-1}^*\cdot\dot\Psi_{k-1}\cdot\cos\Psi_{k-1}\cdot T_s$,<br>
$a_{49}=-\sin\Psi_{k-1}-2\cdot\dot\Psi_{k-1}\cdot\cos\Psi_{k-1}\cdot T_s$;

$a_{56}=\psi_{k-1}^*\cdot a_{57}$,<br>
$a_{57}=-(\dot\Psi_{k-1}\cdot\tan\psi_{k-1}+V_{k-1}/L)\cdot T_s$,<br>
$a_{58}=V_{k-1}^*\cdot a_{59}$,<br>
$a_{59}=-\tan\psi_{k-1}\cdot T_s/L$;

$$
\boldsymbol{F}=\left.\dfrac{\partial\boldsymbol{f}}{\partial\boldsymbol{\nu}}\right|_{\boldsymbol{x}=\boldsymbol{x}_{k-1},\boldsymbol{\nu}=\boldsymbol{0}}=
\begin{bmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & f_{36}=a_{36} & f_{37}=a_{37} & f_{38}=a_{38} & f_{39}=a_{39} \\
0 & 0 & 0 & 0 & 0 & f_{46}=a_{46} & f_{47}=a_{47} & f_{48}=a_{48} & f_{49}=a_{49} \\
0 & 0 & 0 & 0 & 0 & f_{56}=a_{56} & f_{57}=a_{57} & f_{58}=a_{58} & f_{59}=a_{59} \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0
\end{bmatrix}
$$

$$
\boldsymbol{z}=
\begin{bmatrix}
\varphi \\
\lambda \\
V_N \\
V_E \\
\end{bmatrix},\qquad
\boldsymbol{H}=
\begin{bmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1 & 0 & 0 & 0 & 0 & 0
\end{bmatrix}
$$

# Extended Kalman filter formulas

$$
\begin{aligned}
\hat{\boldsymbol{x}}_{k|k-1}&=\boldsymbol{f}(\hat{\boldsymbol{x}}_{k-1|k-1}), \\
\boldsymbol{P}_{k|k-1}&=\boldsymbol{A}\cdot\boldsymbol{P}_{k-1|k-1}\cdot\boldsymbol{A}^T+\boldsymbol{F}\cdot\boldsymbol{Q}_{k-1}\cdot\boldsymbol{F}^T, \\
\boldsymbol{K}_k&=\boldsymbol{P}_{k|k-1}\cdot\boldsymbol{H}^T\cdot(\boldsymbol{H}\cdot\boldsymbol{P}_{k|k-1}\cdot\boldsymbol{H}^T+\boldsymbol{R}_k)^{-1}, \\
\hat{\boldsymbol{x}}_{k|k}&=\hat{\boldsymbol{x}}_{k|k-1}+\boldsymbol{K}_k\cdot(\boldsymbol{z}_k-\boldsymbol{H}\cdot\hat{\boldsymbol{x}}_{k|k-1}), \\
\boldsymbol{P}_{k|k}&=(\boldsymbol{I}-\boldsymbol{K}_k\cdot\boldsymbol{H})\cdot\boldsymbol{P}_{k|k-1}
\end{aligned}
$$