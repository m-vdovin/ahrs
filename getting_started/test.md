# Gyroscope Modeling

Let the land vehicle's parameters be defined as follows:
- $\Psi$: Course angle  
- $\Theta$: Pitch angle  
- $\gamma$: Roll angle  
- $V$: Ground speed  
- $V_h$: Vertical speed  
- $\varphi_0$: Initial latitude  
- $\lambda_0$: Initial longitude  
- $h_0$: Initial altitude  

---

We consider the following Cauchy problem:

$$
\left\{
\begin{array}{ll}
\dot\varphi = \dfrac{V \cdot \cos\Psi}{r_{\varphi} + h}, 
& r_{\varphi} = \dfrac{a \cdot (1 - e^2)}{(1 - e^2 \cdot \sin^2\varphi)^{3/2}}, \\[1.2ex]
\dot\lambda = \dfrac{V \cdot \sin\Psi}{(r_{\lambda} + h) \cdot \cos\varphi}, 
& r_{\lambda} = \dfrac{a}{(1 - e^2 \cdot \sin^2\varphi)^{1/2}}, \\[1.2ex]
\dot h = V_h, & t > t_0; \\\\
\varphi = \varphi_0, \quad \lambda = \lambda_0, \quad h = h_0, & t = t_0.
\end{array}
\right.
$$

The transformation matrix from the body frame ($B$) to the navigation frame ($N$) is given by (for the case $\alpha = \beta = 0$):

$$
C_B^N =
\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}
\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix}.
$$

From the kinematic relation

$$
\dot C_B^N = C_B^N \cdot \Omega_B^{B \to N},
$$

we obtain

$$
\Omega_B^{B \to N} = (C_B^N)^{-1} \cdot \dot C_B^N.
$$

Expanding the time derivative of $C_B^N$:

$$
\begin{aligned}
\dot C_B^N
&= 
\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix} \cdot\times
\begin{bmatrix}
0 \\ 0 \\ \dot\Psi
\end{bmatrix} \cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}
\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix} \\
&\quad +
\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix} \cdot\times
\begin{bmatrix}
0 \\ \dot\Theta \\ 0
\end{bmatrix} \cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix} \\
&\quad +
\begin{bmatrix}
\cos\Psi & -\sin\Psi & 0 \\
\sin\Psi & \cos\Psi & 0 \\
0 & 0 & 1
\end{bmatrix}
\cdot
\begin{bmatrix}
\cos\Theta & 0 & \sin\Theta \\
0 & 1 & 0 \\
-\sin\Theta & 0 & \cos\Theta
\end{bmatrix}
\cdot
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & -\sin\gamma \\
0 & \sin\gamma & \cos\gamma
\end{bmatrix} \cdot\times
\begin{bmatrix}
\dot\gamma \\ 0 \\ 0
\end{bmatrix}.
\end{aligned}
$$

The angular velocity vector $\omega_B^{B \to N}$ (body angular rate with respect to the navigation frame, expressed in body coordinates) is:

$$
\omega_B^{B \to N}
=
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & \sin\gamma \\
0 & -\sin\gamma & \cos\gamma
\end{bmatrix}
\cdot
\begin{bmatrix}
\cos\Theta & 0 & -\sin\Theta \\
0 & 1 & 0 \\
\sin\Theta & 0 & \cos\Theta
\end{bmatrix}
\cdot
\begin{bmatrix}
0 \\
0 \\
\dot\Psi
\end{bmatrix}
+
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\gamma & \sin\gamma \\
0 & -\sin\gamma & \cos\gamma
\end{bmatrix}
\cdot
\begin{bmatrix}
0 \\
\dot\Theta \\
0
\end{bmatrix}
+
\begin{bmatrix}
\dot\gamma \\
0 \\
0
\end{bmatrix}.
$$

---

Now consider the transformation from the body frame to the inertial frame ($I$):

$$
C_B^I = C_N^I \cdot C_B^N,
$$

where

$$
C_N^I = (C_I^N)^T, \quad
C_I^N=
\begin{bmatrix}
-\sin\varphi\cdot\cos\Lambda & -\sin\Lambda\cdot\sin\varphi & \cos\varphi \\
-\sin\Lambda & \cos\Lambda & 0 \\
-\cos\Lambda\cdot\cos\varphi & -\sin\Lambda\cdot\cos\varphi & -\sin\varphi
\end{bmatrix}, \quad \Lambda = \lambda + \Omega_E \cdot t
$$

Differentiating:

$$
\dot C_B^I = \dot C_N^I \cdot C_B^N + C_N^I \cdot \dot C_B^N.
$$

The derivative of $C_N^I$ is expressed as

$$
\dot C_N^I = C_N^I \cdot (S_N + \Omega_N),
$$

where

$$
S_N = \times
\begin{bmatrix}
\Omega_E \cdot \cos\varphi \\
0 \\
-\Omega_E \cdot \sin\varphi
\end{bmatrix},
\qquad
\Omega_N = \times
\begin{bmatrix}
\dot\lambda \cdot \cos\varphi \\
-\dot\varphi \\
-\dot\lambda \cdot \sin\varphi
\end{bmatrix}
= \times
\begin{bmatrix}
\omega_N \\
\omega_E \\
\omega_D
\end{bmatrix},
$$

with the components

$$
\omega_N = \dfrac{V \cdot \sin\Psi}{r_{\lambda} + h},
\qquad
\omega_E = -\dfrac{V \cdot \cos\Psi}{r_{\varphi} + h},
\qquad
\omega_D = -\dfrac{V \cdot \sin\Psi}{r_{\lambda} + h} \cdot \tan\varphi.
$$

The body-frame angular velocity relative to inertial space is then

$$
\begin{aligned}
\Omega_B &= (C_B^I)^{-1} \cdot \dot C_B^I \\
&= (C_B^N)^{-1} \cdot (C_N^I)^{-1} \cdot \left\{ \dot C_N^I \cdot C_B^N + C_N^I \cdot \dot C_B^N \right\} \\
&= (C_B^N)^{-1} \cdot (S_N + \Omega_N) \cdot C_B^N + \Omega_B^{B \to N}.
\end{aligned}
$$

Thus, the angular velocity vector expressed in the body frame is

$$
\begin{aligned}
\omega_B &= (C_B^N)^{-1} \cdot (s_N + \omega_N) + \omega_B^{B \to N} \\ 
&= (C_B^N)^T \cdot (s_N + \omega_N) + \omega_B^{B \to N}.
\end{aligned}
$$

---

## Discrete-Time Implementation

We now derive the vector $\omega_B$ using the matrix $C_B^I$.

Let $\Delta t$ be a constant time step, and let $B_k$ denote the matrix $C_B^I$ at time $t_k$, and $\omega_k$ the vector $\omega_B$ at the same instant.

Assume the update

$$
B_k = B_{k-1} \cdot \Delta B_k, \qquad t \in (t_{k-1},\, t_k = t_{k-1} + \Delta t],
$$

with the initial condition

$$
\Delta B_k(t_{k-1}) = I.
$$

Differentiating with respect to time:

$$
\dot B_k = \dot B_{k-1} \cdot \Delta B_k + B_{k-1} \cdot \Delta \dot B_k.
$$

Using the relation $\dot B = B \cdot \Omega$, we get

$$
B_k \cdot \Omega_k = B_{k-1} \cdot \Omega_{k-1} \cdot \Delta B_k + B_{k-1} \cdot \Delta B_k \cdot \Delta \Omega_k.
$$

Hence,

$$
\Omega_k = (\Delta B_k)^{-1} \cdot \Omega_{k-1} \cdot \Delta B_k + \Delta \Omega_k,
$$

and correspondingly,

$$
\begin{aligned}
\omega_k &= (\Delta B_k)^{-1} \cdot \omega_{k-1} + \Delta \omega_k \\
&= (\Delta B_k)^T \cdot \omega_{k-1} + \Delta \omega_k,,
\end{aligned}
$$

with

$$
\Delta \omega_k(t_{k-1}) = 0.
$$

The incremental rotation $\Delta B_k$ corresponds to an incremental angle vector $\Delta \phi_k$, leading to the incremental angular velocity $\Delta \omega_k$. The exact relation is

$$
\Delta \omega_k
=
\left\{
I + \frac{\cos|\Delta \phi_k| - 1}{|\Delta \phi_k|^2} \cdot \Delta \Phi_k
+ \frac{|\Delta \phi_k| - \sin|\Delta \phi_k|}{|\Delta \phi_k|^3} \cdot \Delta \Phi_k^2
\right\}
\cdot \Delta \dot \phi_k,
$$

where $\Delta \phi_k(t_{k-1}) = 0$.

For small $\Delta t$, we may approximate

$$
\Delta \omega_k
\approx
\left\{
I + \frac{\cos|\Delta \phi_k| - 1}{|\Delta \phi_k|^2} \cdot \Delta \Phi_k
+ \frac{|\Delta \phi_k| - \sin|\Delta \phi_k|}{|\Delta \phi_k|^3} \cdot \Delta \Phi_k^2
\right\}
\cdot \frac{\Delta \phi}{\Delta t}.
$$

---

# Accelerometer Modelling

The basic equation is the following:

$$
\begin{aligned}
\dot w_B = (C_B^N)^T \cdot \left\{((2 \cdot S_N + \Omega_N) \cdot v_N + \dot v_N) - (g_{m,N}(r^A) - S_N^2 \cdot r_N^B) \right\} + (\Omega_B^2 + \dot\Omega_B) \cdot p_A.
\end{aligned}
$$
