# Attitude

Transformation matrix of the inertial frame into the navigation frame has the following form ([Coordinate frames, (C.1)](../getting_started/coordinate_frames.md))<br>
$C_I^N=R_j(\pi/2+\varphi)\cdot R_k(-\lambda-\Omega_E\cdot t)$,<br>
where:<br>
- $R_j(\pi/2+\varphi)=\begin{bmatrix} \cos(\pi/2+\varphi) & 0 & \sin(\pi/2+\varphi) \\
0 & 1 & 0 \\ -\sin(\pi/2+\varphi) & 0 & \cos(\pi/2+\varphi) \end{bmatrix}=\begin{bmatrix} -\sin\varphi & 0 & \cos\varphi \\
0 & 1 & 0 \\ -\cos\varphi & 0 & -\sin\varphi \end{bmatrix}$,
- $R_k(-\lambda-\Omega_E\cdot t)=\begin{bmatrix} \cos(-\lambda-\Omega_E\cdot t) & -\sin(-\lambda-\Omega_E\cdot t) & 0 \\ \sin(-\lambda-\Omega_E\cdot t) & \cos(-\lambda-\Omega_E\cdot t) & 0 \\ 0 & 0 & 1 \end{bmatrix}=\begin{bmatrix} \cos\Lambda & \sin\Lambda & 0 \\ -\sin\Lambda & \cos\Lambda & 0 \\ 0 & 0 & 1 \end{bmatrix}$,
- $C_I^N=\begin{bmatrix} -\sin\varphi\cdot\cos\Lambda & -\sin\Lambda\cdot\sin\varphi & \cos\varphi \\ -\sin\Lambda & \cos\Lambda & 0 \\ -\cos\Lambda\cdot\cos\varphi & -\sin\Lambda\cdot\cos\varphi & -\sin\varphi \end{bmatrix}$.

## Kinematic equation of angular motion of a vehicle

The transformation matrix of the body frame into the navigation frame can be represented as follows<br>
$C_B^N=C_I^N\cdot C_B^I$.

Along with this we have<br>
$$ \dot C_B^I=C_B^I\cdot\Omega_B \tag{A.1}$$
and<br>
$$\begin{align*} \dot C_I^N&=\dot R_j(\pi/2+\varphi)\cdot R_k(-\lambda-\Omega_E\cdot t)+R_j(\pi/2+\varphi)\cdot\dot R_k(-\lambda-\Omega_E\cdot t) \\ &=R_j\times\begin{bmatrix} 0 \\ \dot\varphi \\ 0 \end{bmatrix}\cdot R_k+R_j\cdot R_k\times\begin{bmatrix} 0 \\ 0 \\ -\dot\lambda-\Omega_E \end{bmatrix}\quad(\text{the arguments for }R_j\text{ and }R_k\text{ are omitted for convenience}) \\ &=R_j\times\begin{bmatrix} 0 \\ \dot\varphi \\ 0 \end{bmatrix}\cdot R_j^{-1}\cdot C_I^N+C_I^N\times\begin{bmatrix} 0 \\ 0 \\ -\dot\lambda-\Omega_E \end{bmatrix}\cdot(C_I^N)^{-1}\cdot C_I^N \\ &=\left(\times\begin{bmatrix} 0 \\ \dot\varphi \\ 0 \end{bmatrix}+\times\begin{bmatrix} -(\dot\lambda+\Omega_E)\cdot\cos\varphi \\ 0 \\ (\dot\lambda+\Omega_E)\cdot\sin\varphi \end{bmatrix}\right)\cdot C_I^N \\ &=\times\begin{bmatrix} -(\dot\lambda+\Omega_E)\cdot\cos\varphi \\ \dot\varphi \\ (\dot\lambda+\Omega_E)\cdot\sin\varphi \end{bmatrix}\cdot C_I^N \\ &=-(S_N+\Omega_N)\cdot C_I^N \tag{A.2} \end{align*}$$
where:
- $S_N$ is the skew matrix corresponding to the angular velocity of the Earth's rotation in projections onto the axes of the navigation frame;
- $\Omega_N$ is the skew matrix corresponding to the angular velocity of the rotation of the navigation frame relative to the inertial frame in projections onto the axes of the navigation frame.

$S_N=\times\begin{bmatrix} \Omega_E\cdot\cos\varphi \\ 0 \\ -\Omega_E\cdot\sin\varphi \end{bmatrix},\quad\Omega_N=\times\begin{bmatrix} \dot\lambda\cdot\cos\varphi \\ -\dot\varphi \\ -\dot\lambda\cdot\sin\varphi \end{bmatrix}=\times\begin{bmatrix} \omega_N \\ \omega_E \\ \omega_D \end{bmatrix}$,

where:
- $\omega_N=\dfrac{v_E}{r_{\lambda}+h},\quad\omega_E=-\dfrac{v_N}{r_{\varphi}+h},\quad\omega_D=-\dfrac{v_E}{r_{\lambda}+h}\cdot\tan\varphi$;

$v_N,v_E$ are the projections of the vehicle velocity onto the axes of the navigation frame;
$r_{\varphi},r_{\lambda}$ are the radii of curvature of the reference ellipsoid in north-south and east-west directions, respectively; $h$ – altitude above the reference ellipsoid.

Since<br>
$C_N^I=(C_I^N)^{T}$<br>
and hence<br>
$\dot C_N^I=\dfrac{d}{dt}(C_I^N)^{T}=(\dot C_I^N)^{T}$ (component-wise differentiation is used)<br>
we have<br>
$$ \dot C_N^I=C_N^I\cdot(S_N+\Omega_N). \tag{A.2'} $$