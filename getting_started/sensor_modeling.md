
# Gyroscope modeling

Let the land vehicle's parameters be defined as follows:
- $\Psi$: Course angle
- $\Theta$: Pitch angle
- $\gamma$: Roll angle
- $V$: Ground speed
- $V_h$: Vertical speed
- $\varphi_0$: Initial latitude
- $\lambda_0$: Initial longitude
- $h_0$: Initial altitude
- $\Omega_E$: Earth spin velocity

##  Approach based on angles

In this case we have:

Cauchy problem

$\left\{\begin{array}{ll} \dot\varphi=\dfrac{V\cdot\cos\Psi}{r_{\varphi}+h},\quad r_{\varphi}=\dfrac{a\cdot(1-e^2)}{(1-e^2\cdot\sin^2\varphi)^{3/2}}, \\ \dot\lambda=\dfrac{V\cdot\sin\Psi}{(r_{\lambda}+h)\cdot\cos\varphi},\quad r_{\lambda}=\dfrac{a}{(1-e^2\cdot\sin^2\varphi)^{1/2}}, \\
\dot h=V_h &\quad(t>t_0); \\\\ \varphi=\varphi_0,\quad\lambda=\lambda_0,\quad h=h_0 &\quad(t=t_0) \end{array}\right.$

$$
C_B^N=
\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix}\quad(\alpha=\beta=0\text{ case})
$$

$\dot C_B^N=C_B^N\cdot\Omega_B^{B\rightarrow N}\quad\Rightarrow\quad\Omega_B^{B\rightarrow N}=(C_B^N)^{-1}\cdot\dot C_B^N$

$$
\begin{aligned}
\dot C_B^N=
&\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}\cdot
\times\dot\Psi\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix} \\
&\quad+\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}\cdot
\times\dot\Theta\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix} \\
&\quad+\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix}\cdot
\times\dot\gamma
\end{aligned}
$$

$\omega_B^{B\rightarrow N}=
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & \sin\gamma \\
0 & -\sin\gamma & \cos\gamma
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\Theta & 0 & -\sin\Theta \\
0 & 1 & 0 \\
\sin\Theta & 0 & \cos\Theta
\end{bmatrix}\cdot
\begin{bmatrix}
0 \\
0 \\
\dot\Psi
\end{bmatrix}+
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & \sin\gamma \\
0 & -\sin\gamma & \cos\gamma
\end{bmatrix}\cdot
\begin{bmatrix}
0 \\
\dot\Theta \\
0
\end{bmatrix}+
\begin{bmatrix}
\dot\gamma \\
0 \\
0
\end{bmatrix}
$

---

$$
C_I^N=
\begin{bmatrix}
-\sin\varphi\cdot\cos\Lambda & -\sin\Lambda\cdot\sin\varphi & \cos\varphi \\
-\sin\Lambda & \cos\Lambda & 0 \\
-\cos\Lambda\cdot\cos\varphi & -\sin\Lambda\cdot\cos\varphi & -\sin\varphi
\end{bmatrix},\quad\Lambda=\lambda+\Omega_E\cdot t
$$

$C_B^I=C_N^I\cdot C_B^N\quad\Rightarrow\quad\dot C_B^I=\dot C_N^I\cdot C_B^N+C_N^I\cdot\dot C_B^N$

$\dot C_N^I=C_N^I\cdot(S_N+\Omega_N)$

$S_N=\times\begin{bmatrix} \Omega_E\cdot\cos\varphi \\ 0 \\ -\Omega_E\cdot\sin\varphi \end{bmatrix},\quad\Omega_N=\times\begin{bmatrix} \dot\lambda\cdot\cos\varphi \\ -\dot\varphi \\ -\dot\lambda\cdot\sin\varphi \end{bmatrix}=\times\begin{bmatrix} \omega_N \\ \omega_E \\ \omega_D \end{bmatrix}$,

where:
- $\omega_N=\dfrac{V\cdot\sin\Psi}{r_{\lambda}+h},\quad\omega_E=-\dfrac{V\cdot\cos\Psi}{r_{\varphi}+h},\quad\omega_D=-\dfrac{V\cdot\sin\Psi}{r_{\lambda}+h}\cdot\tan\varphi$;

$\begin{aligned} \Omega_B&=(C_B^I)^{-1}\cdot\dot C_B^I \\ &=(C_B^N)^{-1}\cdot(C_N^I)^{-1}\cdot\left\{\dot C_N^I\cdot C_B^N+C_N^I\cdot\dot C_B^N\right\} \\ &=(C_B^N)^{-1}\cdot(S_N+\Omega_N)\cdot C_B^N+\Omega_B^{B\rightarrow N} \end{aligned}$

---

$\omega_B=(C_B^N)^{-1}\cdot(s_N+\omega_N)+\omega_B^{B\rightarrow N}$

##  Approach based on DCM matrix

Derivation of the vector $\omega_B$ using the matrix $C_B^I$.

Let $\Delta t$ be a constant and let $B$ denote the matrix $C_B^I$ and $\omega$ denote the vector $\omega_B$.

$B_k=B_{k-1}\cdot\Delta B_k,\quad t\in(t_{k-1},t_{k}=t_{k-1}+\Delta t],\quad\Delta B_k(t_{k-1})=I$

$\dot B_k=\dot B_{k-1}\cdot\Delta B_k+B_{k-1}\cdot\Delta\dot B_k \\ B_k\cdot\Omega_k=B_{k-1}\cdot\Omega_{k-1}\cdot\Delta B_k+B_{k-1}\cdot\Delta B_k\cdot\Delta\Omega_k \\ \Omega_k=(\Delta B_k)^{-1}\cdot\Omega_{k-1}\cdot\Delta B_k+\Delta\Omega_k$

$\omega_k=(\Delta B_k)^{-1}\cdot\omega_{k-1}+\Delta\omega_k,\quad\Delta\omega_k(t_{k-1})=0$

$\Delta B_k\leftrightarrow\Delta_k\phi\rightarrow\Delta\omega_k$

$\Delta\omega_k=\left\{I+\dfrac{\cos|\Delta\phi_k|-1}{|\Delta\phi_k|^2}\cdot\Delta\Phi_k+\dfrac{|\Delta\phi_k|-\sin|\Delta\phi_k|}{|\Delta\phi_k|^3}\cdot\Delta\Phi_k^2\right\}\cdot\Delta\dot\phi_k\quad\Delta\phi_k(t_{k-1})=0$

$\Delta\omega_k\approx\left\{I+\dfrac{\cos|\Delta\phi_k|-1}{|\Delta\phi_k|^2}\cdot\Delta\Phi_k+\dfrac{|\Delta\phi_k|-\sin|\Delta\phi_k|}{|\Delta\phi_k|^3}\cdot\Delta\Phi_k^2\right\}\cdot\dfrac{\Delta\phi}{\Delta t}$
