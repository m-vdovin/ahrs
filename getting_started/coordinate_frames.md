# Coordinate frames and transformation matrices

Coordinate frames:
- $I$ (Inertial, $xyz$) stands for the Earth-centered inertial ([$ECI$](https://en.wikipedia.org/wiki/Earth-centered_inertial)) J2000 frame;
- $N$ (Navigation, $NED$) stands for the North-East-Down ([$NED$](https://en.wikipedia.org/wiki/Local_tangent_plane_coordinates)) frame, where the $D$-axis is directed downwards along the ellipsoidal normal ([WGS-84](https://en.wikipedia.org/wiki/World_Geodetic_System#WGS84));
- $B$ (Body, $x_By_Bz_B$) is the body-fixed frame, where the $x_B$-axis is directed forward along the vehicle longitudinal axis, the $z_B$-axis lies in the plane of symmetry pointing downward (perpendicular to $x_B$) and the $y_B$-axis is perpendicular to the $x_Bz_B$ plane, pointing to the right;
- $A$ (Accelerometers, $x_Ay_Az_A$) is the accelerometer reference frame;
- $\Gamma$ (Gyroscopes, $x_{\Gamma}y_{\Gamma}z_{\Gamma}$) is the gyroscope reference frame;
- $D$ (Devices, $x_Dy_Dz_D$) is the devices frame, used to fuse measurements from multiple devices.

---

Angles used to define transformation matrices:
- $\varphi$ – geodetic (*not geocentric!*) latitude;
- $\lambda$ – longitude (in usual manner);
- $\Omega_E$ – angular velocity of the Earth (scalar);
- $\Lambda=\lambda+\Omega_E\cdot t$ – Longitude (relative to a time-fixed reference point);
- $\Psi$ – course (*not heading!*) angle, defined as the angle from the North (or the local meridian) to the orthogonal projection of the vehicle velocity onto the $NE$-plane;
- $\Theta$ – pitch angle, defined as the angle from the $NE$-plane to the vehicle velocity (equals zero for a land vehicle moving on the local horizontal plane);
- $\gamma$ – roll is angle ... (equals zero for a land vehicle moving on the local horizontal plane with the zero tilt);
- $\alpha$ – angle of attack (for aircraft) or incline angle (for land vehicle);
- $\beta$ – side-slip angle.

---

Transformation matrix from inertial to navigation frame
- $C_I^N=\|c_{i,j}^{I\rightarrow N}\|_{3\times3}: I\rightarrow N$;
- $v_N = C_I^N\cdot v$, where $v$ represents the coordinates of a vector in the corresponding frame, for the inertial frame the subscript $I$ is omitted;
- $[i\ j\ k] = [i_N\ j_N\ k_N]\cdot C_I^N$, where $i,j,k$ are the basis vectors of the corresponding frame.
$$
\begin{bmatrix}
N \\
E \\
D
\end{bmatrix}=
C_I^N\cdot
\begin{bmatrix}
x \\
y \\
z
\end{bmatrix},
\quad
C_I^N=
\begin{bmatrix}
-\sin\varphi & 0 & \cos\varphi \\
0 & 1 & 0 \\
-\cos\varphi & 0 & -\sin\varphi
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\Lambda & \sin\Lambda & 0 \\
-\sin\Lambda & \cos\Lambda & 0 \\
0 & 0 & 1
\end{bmatrix}=
\begin{bmatrix}
-\sin\varphi\cdot\cos\Lambda & -\sin\Lambda\cdot\sin\varphi & \cos\varphi \\
-\sin\Lambda & \cos\Lambda & 0 \\
-\cos\Lambda\cdot\cos\varphi & -\sin\Lambda\cdot\cos\varphi & -\sin\varphi
\end{bmatrix}.
$$

<details>
<summary>Python implementation for <i>C<sub>I</sub><sup>N</sup></i></tag>:</summary>

```python
from sympy import symbols, Matrix, pi, cos, sin

phi, Lambda = symbols('phi Lambda')
```
  
```python
Rj = Matrix((
    (cos(pi / 2 + phi), 0, sin(pi / 2 + phi)),
    (0, 1, 0),
    (-sin(pi / 2 + phi), 0, cos(pi / 2 + phi))
))
Rk = Matrix((
    (cos(-Lambda), -sin(-Lambda), 0),
    (sin(-Lambda), cos(-Lambda), 0),
    (0, 0, 1)
))
C_IN = Rj * Rk
#                             D'(k)             z(k)
#               Rj            |      Rk         |  x(i)
#         N(i)  ->            |      ->         | /
#     ⎽⎼⎻⎺          N'(i) ____|        y(j) ____|/
#    /\                      /
#   /  \                    /
# E(j)  \                 E(j)
#       D(k)
# z
# |
# |
# |_____
#  \/  phi
#   \
#    \
#     D
print(C_IN)
```
```python
Matrix([[-sin(phi)*cos(Lambda), -sin(Lambda)*sin(phi), cos(phi)], [-sin(Lambda), cos(Lambda), 0], [-cos(Lambda)*cos(phi), -sin(Lambda)*cos(phi), -sin(phi)]])
```
</details><br>

---

Transformation matrix from body to navigation frame
- $C_B^N=\|c_{i,j}^{B\rightarrow N}\|_{3\times3}: B\rightarrow N$;
- $v_N = C_B^N\cdot v_B$;<br>
- $[i_B\ j_B\ k_B] = [i_N\ j_N\ k_N]\cdot C_B^N$.
$$
\begin{bmatrix}
N \\
E \\
D
\end{bmatrix}=
C_B^N\cdot
\begin{bmatrix}
x_B \\
y_B \\
z_B
\end{bmatrix},
\quad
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
\end{bmatrix},\quad\text{if }\alpha=0\text{ and }\beta=0;
$$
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
0 & \cos\gamma' & -\sin\gamma' \\
0 & \sin\gamma' & \cos\gamma'
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\beta & \sin\beta & 0 \\
-\sin\beta & \cos\beta & 0 \\
0 & 0 & 1
\end{bmatrix}\cdot
\begin{bmatrix}
\cos\alpha & 0 & \sin\alpha \\
0 & 1 & 0 \\
-\sin\alpha & 0 & \cos\alpha
\end{bmatrix}.
$$
The following equations hold for $\gamma'$:<br>
$\left\{\begin{array}{l} a\cdot\cos\gamma'+b\cdot\sin\gamma'=-c, \\ \cos^2\gamma'+\sin^2\gamma'=1; \end{array}\right.$

where:
- $a=-\cos\Theta\cdot\cos\alpha\cdot\sin\gamma$,
- $b=\cos\Theta\cdot(\sin\alpha\cdot\sin\beta\cdot\sin\gamma+\cos\beta\cdot\cos\gamma)$,
- $c=\sin\Theta\cdot(\sin\alpha\cdot\cos\beta\cdot\sin\gamma−\sin\beta\cdot\cos\gamma)$.

Python implementation is provided in the [`trans_mat_calc.ipynb`](trans_mat_calc.ipynb) file.
