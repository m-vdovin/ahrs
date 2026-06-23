# Poisson equation

$[i\ j\ k]$ – an orthonormal basis of an inertial frame;<br>
$r$ – the column-vector of coordinates in the inertial frame of a rigid rod rotating around its end fixed at the center of the inertial frame;<br>
$[i_B\ j_B\ k_B]$ – an orthonormal basis of a body frame rigidly bound with the rod, $r_B$ – the column-vector of coordinates in the body frame of the rod;<br>
$B(\equiv C_B^I)$ – matrix of transformation from the body frame to the inertial frame<br>

We have<br>
$r=B\cdot r_B$ and $\dot r=\dot B\cdot r_B$.<br>

Physically<br>
$\dot r=\omega\times r=\Omega\cdot r$,<br>
where
- $\Omega$ – skew matrix corresponding to $\omega$ – the column-vector of coordinates in the inertial frame of the angular velocity.

Hence<br>
$\dot r=\Omega\cdot r=B\cdot\Omega_B\cdot B^{-1}\cdot B\cdot r_B=B\cdot\Omega_B\cdot r_B$,<br>
or<br>
$\dot B\cdot r_B=B\cdot\Omega_B\cdot r_B$ for arbitrary $r_B$.


Poisson equation (**orthonormal basis case**):<br>
$\dot B=B\cdot\Omega_B$,<br>
- $\Omega_B$ – skew matrix corresponding to the angular velocity vector $\omega_B$ with coordinates in the body frame.

# Poisson equation generalization

$[e\ f\ g]$ – some basis vectors with known coordinates in the body frame<br>
$[e\ f\ g]=[i_B\ j_B\ k_B]\cdot C=[i_B\ j_B\ k_B]\cdot\begin{bmatrix} c_{11} & c_{12} & c_{13} \\ c_{21} & c_{22} & c_{23} \\ c_{31} & c_{32} & c_{33} \end{bmatrix},\quad c_e=\begin{bmatrix} c_{11} \\ c_{21} \\ c_{31} \end{bmatrix},\ c_f=\begin{bmatrix} c_{12} \\ c_{22} \\ c_{32} \end{bmatrix},\ c_g=\begin{bmatrix} c_{13} \\ c_{23} \\ c_{33} \end{bmatrix},\quad C=[c_e\ c_f\ c_g]$;

$C^{-1}=\dfrac{1}{\det C}\cdot\begin{bmatrix} (c_f\times c_g)^T \\ (c_g\times c_e)^T \\ (c_e\times c_f)^T \end{bmatrix}$.

$\dot B\cdot C=B\cdot\Omega_B\cdot C=B\cdot C\cdot(C^{-1}\cdot\Omega_B\cdot C)\quad\Rightarrow\quad\dot A=A\cdot(C^{-1}\cdot\Omega_B\cdot C),\quad A=B\cdot C$.

$\begin{aligned} C^{-1}\cdot\Omega_B\cdot C&=\dfrac{1}{\det C}\cdot\begin{bmatrix} (c_f\times c_g)^T \\ (c_g\times c_e)^T \\ (c_e\times c_f)^T \end{bmatrix}\cdot\Omega_B\cdot[c_e\ c_f\ c_g] \\ &=\dfrac{1}{\det C}\cdot\begin{bmatrix} ((c_f\times c_g)\times\omega_B)^T \\ ((c_g\times c_e)\times\omega_B)^T \\ ((c_e\times c_f)\times\omega_B)^T \end{bmatrix}\cdot[c_e\ c_f\ c_g] \\ &=\dfrac{1}{\det C}\cdot\begin{bmatrix} ((c_f\times c_g)\times\omega_B,c_e) & ((c_f\times c_g)\times\omega_B,c_f) & ((c_f\times c_g)\times\omega_B,c_g) \\ ((c_g\times c_e)\times\omega_B,c_e) & ((c_g\times c_e)\times\omega_B,c_f) & ((c_g\times c_e)\times\omega_B,c_g) \\ ((c_e\times c_f)\times\omega_B,c_e) & ((c_e\times c_f)\times\omega_B,c_f) & ((c_e\times c_f)\times\omega_B,c_g) \end{bmatrix};\end{aligned}$

$(c_1\times c_2)\times\omega=-\omega\times(c_1\times c_2)=-c_1\cdot(\omega,c_2)+c_2\cdot(\omega,c_1)$ (["bac-cab" rule](https://en.wikipedia.org/wiki/Triple_product#Vector_triple_product));

$\begin{aligned} C^{-1}\cdot\Omega_B\cdot C&=\dfrac{1}{\det C}\cdot\begin{bmatrix} (-c_f\cdot(\omega_B,c_g)+c_g\cdot(\omega_B,c_f),c_e) & (-c_f\cdot(\omega_B,c_g)+c_g\cdot(\omega_B,c_f),c_f) & (-c_f\cdot(\omega_B,c_g)+c_g\cdot(\omega_B,c_f),c_g) \\ (-c_g\cdot(\omega_B,c_e)+c_e\cdot(\omega_B,c_g),c_e) & (-c_g\cdot(\omega_B,c_e)+c_e\cdot(\omega_B,c_g),c_f) & (-c_g\cdot(\omega_B,c_e)+c_e\cdot(\omega_B,c_g),c_g) \\ (-c_e\cdot(\omega_B,c_f)+c_f\cdot(\omega_B,c_e),c_e) & (-c_e\cdot(\omega_B,c_f)+c_f\cdot(\omega_B,c_e),c_f) & (-c_e\cdot(\omega_B,c_f)+c_f\cdot(\omega_B,c_e),c_g) \end{bmatrix} \\ &=\dfrac{1}{\det C}\cdot\begin{bmatrix} -(c_e,c_f)\cdot(c_g,\omega_B)+(c_e,c_g)\cdot(c_f,\omega_B) & (c_f,c_g)\cdot(c_f,\omega_B)-|c_f|^2\cdot(c_g,\omega_B) & -(c_f,c_g)\cdot(c_g,\omega_B)+|c_g|^2\cdot(c_f,\omega_B) \\ -(c_e,c_g)\cdot(c_e,\omega_B)+|c_e|^2\cdot(c_g,\omega_B) & -(c_f,c_g)\cdot(c_e,\omega_B)+(c_e,c_f)\cdot(c_g,\omega_B) & (c_e,c_g)\cdot(c_g,\omega_B)-|c_g|^2\cdot(c_e,\omega_B) \\ (c_e,c_f)\cdot(c_e,\omega_B)-|c_e|^2\cdot(c_f,\omega_B) & -(c_e,c_f)\cdot(c_f,\omega_B)+|c_f|^2\cdot(c_e,\omega_B) & -(c_e,c_g)\cdot(c_f,\omega_B)+(c_f,c_g)\cdot(c_e,\omega_B) \end{bmatrix} \\ &=\begin{bmatrix} 0 & -(c_g,\omega_B)& (c_f,\omega_B) \\ (c_g,\omega_B) & 0 & -(c_e,\omega_B) \\ -(c_f,\omega_B) & (c_e,\omega_B) & 0\end{bmatrix}\cdot\dfrac{1}{\det C}\cdot\begin{bmatrix} |c_e|^2 & (c_e,c_f) & (c_e,c_g) \\ (c_e,c_f) & |c_f|^2 & (c_f,c_g) \\ (c_e,c_g) & (c_f,c_g) & |c_g|^2 \end{bmatrix}.\end{aligned}$

Poisson equation (**arbitrary basis case**):<br>
$\dot A=A\cdot\Omega_D\cdot I$,<br>
$\Omega_D=\begin{bmatrix} 0 & -(c_g,\omega_B)& (c_f,\omega_B) \\ (c_g,\omega_B) & 0 & -(c_e,\omega_B) \\ -(c_f,\omega_B) & (c_e,\omega_B) & 0 \end{bmatrix},\quad I=\dfrac{1}{\det C}\cdot\begin{bmatrix} |c_e|^2 & (c_e,c_f) & (c_e,c_g) \\ (c_e,c_f) & |c_f|^2 & (c_f,c_g) \\ (c_e,c_g) & (c_f,c_g) & |c_g|^2 \end{bmatrix}$.