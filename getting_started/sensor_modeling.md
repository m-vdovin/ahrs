
# Gyroscope modeling

Lets's known:
- $\Psi$
- $\Theta$
- $\gamma$
- $V$
- $\varphi_0$
- $\lambda_0$
- $h$

---

In this case we have:

Cauchy problem

$\left\{\begin{array}{ll} \dot\varphi=\dfrac{V\cdot\cos\Psi}{r_{\varphi}+h},\quad r_{\varphi}=\dfrac{a\cdot(1-e^2)}{(1-e^2\cdot\sin^2\varphi)^{3/2}}, \\ \dot\lambda=\dfrac{V\cdot\sin\Psi}{(r_{\lambda}+h)\cdot\cos\varphi},\quad r_{\lambda}=\dfrac{a}{(1-e^2\cdot\sin^2\varphi)^{1/2}} & \quad(t>t_0); \\\\ \varphi=\varphi_0,\quad\lambda=\lambda_0 & \quad(t=t_0) \end{array}\right.$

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
\times\dot\gamma\quad(\alpha=\beta=0\text{ case})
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

$C_B^I=C_N^I\cdot C_B^N\quad\Rightarrow\quad\dot C_B^I=\dot C_N^I\cdot C_B^N+C_N^I\cdot\dot C_B^N$

$\dot C_N^I=C_N^I\cdot(S_N+\Omega_N)$

$S_N=\times\begin{bmatrix} \Omega_E\cdot\cos\varphi \\ 0 \\ -\Omega_E\cdot\sin\varphi \end{bmatrix},\quad\Omega_N=\times\begin{bmatrix} \dot\lambda\cdot\cos\varphi \\ -\dot\varphi \\ -\dot\lambda\cdot\sin\varphi \end{bmatrix}=\times\begin{bmatrix} \omega_N \\ \omega_E \\ \omega_D \end{bmatrix}$,

where:
- $\omega_N=\dfrac{V\cdot\sin\Psi}{r_{\lambda}+h},\quad\omega_E=-\dfrac{V\cdot\cos\Psi}{r_{\varphi}+h},\quad\omega_D=-\dfrac{V\cdot\sin\Psi}{r_{\lambda}+h}\cdot\tan\varphi$;

$\begin{aligned} \Omega_B&=(C_B^I)^{-1}\cdot\dot C_B^I \\ &=(C_B^N)^{-1}\cdot(C_N^I)^{-1}\cdot\left[\dot C_N^I\cdot C_B^N+C_N^I\cdot\dot C_B^N\right] \\ &=(C_B^N)^{-1}\cdot(S_N+\Omega_N)\cdot C_B^N+\Omega_B^{B\rightarrow N} \end{aligned}$

---

$\omega_B=(C_B^N)^{-1}\cdot(s_N+\omega_N)+\omega_B^{B\rightarrow N}$
