
# State vector

$\boldsymbol{x}=[\delta\phi_1\ \delta\phi_2\ \delta\phi_3\ \delta v_N\ \delta v_E\ \delta v_D\ \delta\varphi|\textcolor{blue}{\delta S}\ \delta\lambda|\textcolor{blue}{\delta L}\ \delta h|\textcolor{blue}{\delta H}\ \tau_{\Gamma1}\ \tau_{\Gamma2}\ \tau_{\Gamma3}\ \tau_{A1}\ \tau_{A2}\ \tau_{A3}]_{15\times1}^T$
- $\delta\phi_{1,2,3}$ are the attitude errors;
- $\delta v_{N,E,D}$ are the velocity errors;
- $\delta\varphi,\delta\lambda,\delta h$ are the position errors;
- $\delta S,\delta L$ are the errors of the arc lengths along a meridian and a parallel, respectively, propagating from the point with coordinates $\varphi,\lambda,h$;
- $\delta H$ is the error of the height, measured downward and propagating from the point with coordinates $\varphi,\lambda,h$;
- $\tau_{\Gamma1,2,3}$ are the bias of the gyroscopes $\Gamma1,2,3$;
- $\tau_{A1,2,3}$ are the bias of the accelerometers $A1,2,3$.

## Relations between position errors

$\delta S=\delta\varphi\cdot(r_{\varphi}+h),\quad r_{\varphi}=\dfrac{a\cdot(1-e^2)}{(1-e^2\cdot\sin^2\varphi)^{3/2}}$

$\delta L=\delta\lambda\cdot\cos\varphi\cdot(r_{\lambda}+h),\quad r_{\lambda}=\dfrac{a}{(1-e^2\cdot\sin^2\varphi)^{1/2}}$

$\delta H=-\delta h$

## Some properties used below

**P1**. If $r(\delta\phi)=o(|\delta\phi|)$ as $\delta\phi\rightarrow0\ (\delta\phi=[\delta\phi_1\ \delta\phi_2\ \delta\phi_3]^T)$, extending $r$ to the full vector $\boldsymbol{x}$ in the usual manner yields $r(\boldsymbol{x})=o(|\boldsymbol{x}|)$ as $\boldsymbol{x}\rightarrow0$. The same holds for the other subsets of components within the vector $\boldsymbol{x}$.<br>
*Proof*. If $r(\delta\phi)=o(|\delta\phi|)$ as $\delta\phi\rightarrow0$, then $\dfrac{|r(\delta\phi)|}{|\delta\phi|}\rightarrow0$ as $\delta\phi\rightarrow0$ by definition of the little-$o$ notation.<br>
Since $r(\delta\phi)=r(\boldsymbol{x})$ by the definition of the function $r$, and given that $|\delta\phi|\leq|\boldsymbol{x}|$, we have $\dfrac{|r(\boldsymbol{x})|}{|\boldsymbol{x}|}\leq\dfrac{|r(\delta\phi)|}{|\delta\phi|}$. Because $|\delta\phi|\rightarrow0$ as $\boldsymbol{x}\rightarrow0$, it follows that $r(\boldsymbol{x})=o(|\boldsymbol{x}|)$ as $\boldsymbol{x}\rightarrow0$.

**P2**. If $v=M\cdot u$, $v^*=M^*\cdot u^*$, $\delta M=M^*-M$, $\delta u=u^*-u$, where $u,v$ are vectors, $M$ is a matrix, then $\delta v=v^*-v=M^*\cdot\delta u+\delta M\cdot u^*+o(|\delta M|+|\delta u|)$ as $|\delta M|+|\delta u|\rightarrow0$.<br>
*Proof*. The following chain of equations holds:<br>
$\begin{aligned} \delta v&=M^*\cdot u^*-M\cdot u \\ &=M^*\cdot u^*-(M^*-\delta M)\cdot(u^*-\delta u) \\ &=M^*\cdot u^*-M^*\cdot u^*+\delta M\cdot u^*+M^*\cdot\delta u-\delta M\cdot\delta u \\  &=\delta M\cdot u^*+M^*\cdot\delta u-\delta M\cdot\delta u \end{aligned}$<br>
Also we have $|\delta M\cdot\delta u|\leq|\delta M|\cdot|\delta u|\leq(|\delta M|+|\delta u|)\cdot(|\delta M|+|\delta u|)=(|\delta M|+|\delta u|)^2$<br>
therefore $\dfrac{|\delta M\cdot\delta u|}{|\delta M|+|\delta u|}\leq\dfrac{(|\delta M|+|\delta u|)^2}{|\delta M|+|\delta u|}\leq|\delta M|+|\delta u|$,<br>
it follows that $\delta M\cdot\delta u=o(|\delta M|+|\delta u|)$ as $|\delta M|+|\delta u|\rightarrow0$<br>
and, thus, $\delta v=M^*\cdot\delta u+\delta M\cdot u^*+o(|\delta M|+|\delta u|)$ as $|\delta M|+|\delta u|\rightarrow0$.

# Attitude errors
## General case

$\omega=\omega^*-\delta\omega$

$\dot C=C\cdot\Omega,\quad\dot C^*=C^*\cdot\Omega^*$

$\delta C=C\cdot(C^*)^{-1}=C\cdot(C^*)^T\quad\Rightarrow\quad C=\delta C\cdot C^*$

$\begin{aligned} \delta\dot C&=\dot C\cdot(C^*)^T+C\cdot(\dot C^*)^T \\ &=C\cdot\Omega\cdot(C^*)^T+C\cdot(C^*\cdot\Omega^*)^T \\ &=\delta C\cdot C^*\cdot\Omega\cdot(C^*)^T-C\cdot\Omega^*\cdot(C^*)^T \\ &=\delta C\cdot C^*\cdot(\Omega^*-\delta\Omega)\cdot(C^*)^T-\delta C\cdot C\cdot\Omega^*\cdot(C^*)^T \\ &=\delta C\cdot\left\{C^*\cdot(-\delta\Omega)\cdot(C^*)^T\right\} \end{aligned}$

$\begin{aligned} \delta C\leftrightarrow\delta\phi:\quad\delta C\cdot\delta\phi=\delta\phi,\quad\delta C&=I+\dfrac{\sin|\delta\phi|}{|\delta\phi|}\cdot\delta\Phi+\dfrac{1-\cos|\delta\phi|}{|\delta\phi|^2}\cdot\delta\Phi^2 \\ &= I+\delta\Phi+o(|\delta\phi|)\quad\text{as}\quad\delta\phi\rightarrow0 \end{aligned}$

The Bortz equation<br>
$\delta\dot\phi=-C^*\cdot\delta\omega-\dfrac{1}{2}\cdot\delta\Phi\cdot C^*\cdot\delta\omega-\dfrac{1-\frac{|\delta\phi|}{2}\cdot\cot\frac{|\delta\phi|}{2}}{|\delta\phi|^2}\cdot\delta\Phi^2\cdot C^*\cdot\delta\omega$

$\delta\dot\phi=-C^*\cdot\delta\omega+o(|\delta\omega|)\quad\text{as}\quad\delta\omega\rightarrow0\quad(1)$

## Additional properties used

**P3**. $C^*-C=(I-C\cdot(C^*)^{-1})\cdot C^*=(I-\delta C)\cdot C^*\doteq-\delta\Phi\cdot C^*$

**P4**. $(C^*)^{-1}-(C)^{-1}=(C^*)^T-(C)^T=(C^*-C)^T\doteq(-\delta\Phi\cdot C^*)^T=(C^*)^T\cdot(-\delta\Phi)^T=(C^*)^T\cdot\delta\Phi=(C^*)^{-1}\cdot\delta\Phi$

**P5**. $C=R_i\cdot R_j\cdot R_k$<br>
$\begin{aligned} C^*-C&=R_i^*\cdot R_j^*\cdot R_k^*-R_i\cdot R_j\cdot R_k \\ &\doteq(R_i^*-R_i)\cdot R_j^*\cdot R_k^*+R_i^*\cdot(R_j^*\cdot R_k^*-R_j\cdot R_k) \\ &\doteq(R_i^*-R_i)\cdot R_j^*\cdot R_k^*+R_i^*\cdot\left\{(R_j^*-R_j)\cdot R_k^*+R_j^*\cdot(R_k^*-R_k)\right\} \\ &\doteq(R_i^*-R_i)\cdot R_j^*\cdot R_k^*+R_i^*\cdot(R_j^*-R_j)\cdot R_k^*+R_i^*\cdot R_j^*\cdot(R_k^*-R_k) \\ &\doteq-\delta\mathrm{A}\cdot R_i^*\cdot R_j^*\cdot R_k^*-R_i^*\cdot\delta\mathrm{B}\cdot R_j^*\cdot R_k^*-R_i^*\cdot R_j^*\cdot\delta\Gamma\cdot R_k^* \\ &=\left\{-\delta\mathrm{A}-R_i^*\cdot\delta\mathrm{B}\cdot(R_i^*)^{-1}-R_i^*\cdot R_j^*\cdot\delta\Gamma\cdot(R_i^*\cdot R_j^*)^{-1}\right\}\cdot R_i^*\cdot R_j^*\cdot R_k^* \\ &=\left\{-\delta\mathrm{A}-R_i^*\cdot\delta\mathrm{B}\cdot(R_i^*)^{-1}-R_i^*\cdot R_j^*\cdot\delta\Gamma\cdot(R_i^*\cdot R_j^*)^{-1}\right\}\cdot C^* \end{aligned}$

## Relations between attitude errors

From (1) we see that $\delta\dot\phi$ has the opposite sign to $\delta\omega$; hence $\delta\phi$ is opposite to $\delta\alpha$. Consider this in a particular case:<br>
$\begin{aligned} R_i^*&=\begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos(\alpha+\delta\alpha) & -\sin(\alpha+\delta\alpha) \\ 0& \sin(\alpha+\delta\alpha) & \cos(\alpha+\delta\alpha) \end{bmatrix} \\ &=\begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos\delta\alpha & -\sin\delta\alpha \\ 0 & \sin\delta\alpha & \cos\delta\alpha \end{bmatrix}\cdot\begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos\alpha & -\sin\alpha \\ 0 & \sin\alpha & \cos\alpha \end{bmatrix} \end{aligned}$

$R_i^*-R_i\doteq\begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & -\delta\alpha \\ 0 & \delta\alpha & 0 \end{bmatrix}\cdot R_i^*$<br>
the same holds for $R_i^*$ and $R_k^*$.<br>
Consequently, by matching terms using Properties P3 and P5, we obtain<br>
$\delta\phi\doteq\begin{bmatrix} -\delta\alpha \\ 0 \\ 0 \end{bmatrix}+R_i^*\cdot\begin{bmatrix} 0 \\ -\delta\beta \\ 0 \end{bmatrix}+R_i^*\cdot R_j^*\cdot\begin{bmatrix} 0 \\ 0 \\ -\delta\gamma \end{bmatrix}$

Assume, that<br>
$[b_1\ b_2\ b_3]^T$ is the second column of the matrix $R_i^*$,<br>
$[c_1\ c_2\ c_3]^T$ is the third column of the matrix $R_i^*\cdot R_j^*$,<br>
then<br>
$\delta\phi=-\begin{bmatrix} 1 & b_1 & c_1 \\ 0 & b_2 & c_2 \\ 0 & b_3 & c_3 \end{bmatrix}\cdot\begin{bmatrix} \delta\alpha \\ \delta\beta \\ \delta\gamma \end{bmatrix}$<br>
and<br>
$\begin{bmatrix} \delta\alpha \\ \delta\beta \\ \delta\gamma \end{bmatrix}=-\begin{bmatrix} 1 & b_1 & c_1 \\ 0 & b_2 & c_2 \\ 0& b_3 & c_3 \end{bmatrix}^{-1}\cdot\delta\phi$

## Special cases

$C_B^N=C_I^N\cdot C_B^I$

$\dot C_I^N=(-S_N-\Omega_N)\cdot C_I^N,\quad\dot C_B^I=C_B^I\cdot\Omega_B$

$\begin{aligned} \dot C_B^N&=\dot C_I^N\cdot C_B^I+C_I^N\cdot\dot C_B^I \\ &=(-S_N-\Omega_N)\cdot C_I^N\cdot C_B^I+C_I^N\cdot C_B^I\cdot\Omega_B \\ &=(-S_N-\Omega_N)\cdot C_B^N+C_B^N\cdot\Omega_B \\ &=C_B^N\cdot\left\{(C_B^N)^{-1}\cdot(-S_N-\Omega_N)\cdot C_B^N+\Omega_B\right\} \\ \\ &=C_B^N\cdot\Omega,\quad\Omega=(C_B^N)^{-1}\cdot(-S_N-\Omega_N)\cdot C_B^N+\Omega_B \end{aligned}$

---

$\omega=(C_B^N)^{-1}\cdot(-s_N-\omega_N)+\omega_B,\quad\omega^*=(C_B^{*N})^{-1}\cdot(-s_N^*-\omega_N^*)+\omega_B^*$

$\begin{aligned} \delta\dot\phi&\doteq-C_B^{*N}\cdot\delta\omega \\ &=-C_B^{*N}\cdot(\omega^*-\omega) \\ &\doteq-C_B^{*N}\cdot\left\{((C_B^{*N})^{-1}-(C_B^N)^{-1})\cdot(-s_N^*-\omega_N^*)+(C_B^{*N})^{-1}\cdot(-\delta s_N-\delta \omega_N)+\delta\omega_B\right\}&\quad\text{by P2} \\ &\doteq-C_B^{*N}\cdot(C_B^{*N})^{-1}\cdot\delta\Phi\cdot(-s_N^*-\omega_N^*)-(-\delta s_N-\delta \omega_N)-C_B^{*N}\cdot\delta\omega_B&\quad\text{by P4} \\ &=\delta\Phi\cdot(s_N^*+\omega_N^*)+\delta s_N+\delta\omega_N-C_B^{*N}\cdot\delta\omega_B \\ &=(-S_N^*-\Omega_N^*)\cdot\delta\phi+\delta s_N+\delta\omega_N-C_B^{*N}\cdot\delta\omega_B \end{aligned}$

$s_N=\begin{bmatrix} s_N \\ s_E \\ s_D \end{bmatrix}$
- $s_N=\Omega_E\cdot\cos\varphi$,
- $s_E=0$,
- $s_D=-\Omega_E\cdot\sin\varphi$

$\begin{aligned}
&\tfrac{\partial s_N}{\partial\varphi}=-\Omega_E\cdot\sin\varphi\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial s_N}{\partial\lambda}=0, \\
&\tfrac{\partial s_N}{\partial h}=0, \\
\\
&\tfrac{\partial s_E}{\partial\varphi}=0, \\
&\tfrac{\partial s_E}{\partial\lambda}=0, \\
&\tfrac{\partial s_E}{\partial h}=0, \\
\\
&\tfrac{\partial s_D}{\partial\varphi}=-\Omega_E\cdot\cos\varphi\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial s_D}{\partial\lambda}=0, \\
&\tfrac{\partial s_D}{\partial h}=0
\end{aligned}$

$\delta s_N=\begin{bmatrix} \delta s_N \\ \delta s_E \\ \delta s_D \end{bmatrix}\doteq\dfrac{\partial(s_N,s_E,s_D)}{\partial(\varphi,\lambda,h)}\Bigg|_{\begin{array}{l} \scriptstyle\varphi=\varphi^*, \\ \scriptstyle\lambda=\lambda^*, \\ \scriptstyle h=h^* \end{array}}\cdot\begin{bmatrix} \delta\varphi|\textcolor{blue}{\delta S} \\ \delta\lambda|\textcolor{blue}{\delta L} \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}$

$\omega_N=\begin{bmatrix} \omega_N \\ \omega_E \\ \omega_D \end{bmatrix}$
- $\omega_N=\dfrac{v_E}{r_{\lambda}+h},\quad r_{\lambda}=\dfrac{a}{(1-e^2\cdot\sin^2\varphi)^{1/2}}$,
- $\omega_E=-\dfrac{v_N}{r_{\varphi}+h},\quad r_{\varphi}=\dfrac{a\cdot(1-e^2)}{(1-e^2\cdot\sin^2\varphi)^{3/2}}$,
- $\omega_D=-\dfrac{v_E\cdot\tan\varphi}{r_{\lambda}+h}$

$\begin{aligned}
&\tfrac{\partial\omega_N}{\partial v_N}=0, \\
&\tfrac{\partial\omega_N}{\partial v_E}=\dfrac{1}{r_{\lambda}+h}, \\
&\tfrac{\partial\omega_N}{\partial v_D}=0, \\
&\tfrac{\partial\omega_N}{\partial\varphi}=-\dfrac{v_E\cdot r_{\varphi}\textcolor{red}{\cdot e^2}\cdot\cos\varphi\cdot\sin\varphi}{(r_{\lambda} + h)^2\cdot(1-e^2)}\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial\omega_N}{\partial\lambda}=0, \\
&\tfrac{\partial\omega_N}{\partial h}=-\dfrac{v_E}{(r_{\lambda}+h)^2}\bigg|\textcolor{blue}{\cdot(-1)}, \\
\\
&\tfrac{\partial\omega_E}{\partial v_N}=-\dfrac{1}{r_{\varphi}+h}, \\
&\tfrac{\partial\omega_E}{\partial v_E}=0, \\
&\tfrac{\partial\omega_E}{\partial v_D}=0, \\
&\tfrac{\partial\omega_E}{\partial\varphi}=\dfrac{3\cdot v_N\cdot r_{\varphi}^2\textcolor{red}{\cdot e^2}\cdot\cos\varphi\cdot\sin\varphi}{(r_{\varphi} + h)^2\cdot r_{\lambda}\cdot (1-e^2)}\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial\omega_E}{\partial\lambda}=0, \\
&\tfrac{\partial\omega_E}{\partial h}=\dfrac{v_N}{(r_{\varphi}+h)^2}\bigg|\textcolor{blue}{\cdot(-1)}, \\
\\
&\tfrac{\partial\omega_D}{\partial v_N}=0, \\
&\tfrac{\partial\omega_D}{\partial v_E}=-\dfrac{\tan\varphi}{r_{\lambda}+h}, \\
&\tfrac{\partial\omega_D}{\partial v_D}=0, \\
&\tfrac{\partial\omega_D}{\partial\varphi}=\dfrac{v_E\cdot r_{\varphi}\textcolor{red}{\cdot e^2}\cdot\sin^2\varphi}{(r_{\lambda}+h)^2\cdot(1-e^2)}-\dfrac{v_E}{(r_{\lambda}+h)\cdot\cos^2\varphi}\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial\omega_D}{\partial\lambda}=0, \\
&\tfrac{\partial\omega_D}{\partial h}=\dfrac{v_E\cdot\tan\varphi}{(r_{\lambda}+h)^2}\bigg|\textcolor{blue}{\cdot(-1)}
\end{aligned}$

$\delta\omega_N=\begin{bmatrix} \delta\omega_N \\ \delta\omega_E \\ \delta\omega_D \end{bmatrix}\doteq\dfrac{\partial(\omega_N,\omega_E,\omega_D)}{\partial(v_N,v_E,v_D,\varphi,\lambda,h)}\Bigg|_{\begin{array}{l} \scriptstyle v_N=v_N^* \\ \scriptstyle v_E=v_E^* \\ \scriptstyle v_D=v_D^* \\ \scriptstyle\varphi=\varphi^*, \\ \scriptstyle\lambda=\lambda^*, \\ \scriptstyle h=h^* \end{array}}\cdot\begin{bmatrix} \delta v_N \\ \delta v_E \\ \delta v_D \\ \delta\varphi|\textcolor{blue}{\delta S} \\ \delta\lambda|\textcolor{blue}{\delta L} \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}$

$\delta\omega_B=C_D^B\cdot\left\{\begin{bmatrix} \tau_{\Gamma1} \\ \tau_{\Gamma2} \\ \tau_{\Gamma3} \end{bmatrix}+\begin{bmatrix} \nu_{\Gamma1} \\ \nu_{\Gamma2} \\ \nu_{\Gamma3} \end{bmatrix}\right\}$

# Navigation errors
## Velocity

$\begin{aligned} \dot v_N&=-(2\cdot S_N+\Omega_N)\cdot v_N+C_B^N\cdot(\dot w_B-\Omega_B^2\cdot p_A-\dot\Omega_B\cdot p_A)+C_I^N\cdot(g_m(r^A)-S^2\cdot r^B) \\ &=\underbrace{-(2\cdot S_N+\Omega_N)\cdot v_N}_{term_1}+\underbrace{C_B^N\cdot(\dot w_B-\Omega_B^2\cdot p_A-\dot\Omega_B\cdot p_A)}_{term_2}+\underbrace{g_{mN}-S_N^2\cdot r_N^B}_{term_3} \end{aligned}$

$\begin{aligned} \dot v_N^*&=-(2\cdot S_N^*+\Omega_N^*)\cdot v_N^*+C_B^{*N}\cdot(\dot w_B^*-(\Omega_B^*)^2\cdot p_A-\dot\Omega_B^*\cdot p_A)+C_I^{*N}\cdot(g_m(r^{*A})-S^2\cdot r^{*B}) \\ &=-(2\cdot S_N^*+\Omega_N^*)\cdot v_N^*+C_B^{*N}\cdot(\dot w_B^*-(\Omega_B^*)^2\cdot p_A-\dot\Omega_B\cdot p_A)+g_{mN}^*-S_N^{*2}\cdot r_N^{*B} \end{aligned}$

The following are assumed:
- $g_{mN}^*=g_{mN}$,<br>
- $\dot\omega_B^*=\dot\omega_B$, or consequently $\delta\dot\omega_B^*=0$, because the gyro bias is constant

$\begin{aligned} \delta\dot v_N&=\dot v_N^*-\dot v_N \\ &=\left\{-(2\cdot S_N^*+\Omega_N^*)\cdot v_N^*+(2\cdot S_N+\Omega_N)\cdot v_N\right\} \\ &\quad+\left\{C_B^{*N}\cdot(\dot w_B^*-(\Omega_B^*)^2\cdot p_A-\dot\Omega_B\cdot p_A)-C_B^N\cdot(\dot w_B-\Omega_B^2\cdot p_A-\dot\Omega_B\cdot p_A)\right\} \\ &\quad+\left\{g_{mN}-S_N^{*2}\cdot r_N^{*B}-g_{mN}+S_N^2\cdot r_N^B\right\} \\ &\doteq-(2\cdot\delta S_N+\delta\Omega_N)\cdot v_N^*-(2\cdot S_N^*+\Omega_N^*)\cdot\delta v_N \\  &\quad+(C_B^{*N}-C_B^N)\cdot(\dot w_B^*-(\Omega_B^*)^2\cdot p_A-\dot\Omega_B\cdot p_A)+C_B^{*N}\cdot(\delta\dot w_B-(\delta\Omega_B\cdot\Omega_B^*+\Omega_B^*\cdot\delta\Omega_B)\cdot p_A)&\quad\text{(2)} \\ &\quad-(\delta S_N\cdot S_N^*+S_N^*\cdot\delta S_N)\cdot r_N^{*B}-S_N^{*2}\cdot\delta r_N^B \\ &\doteq-\delta\Phi\cdot C_B^{*N}\cdot(\dot w_B^*-(\Omega_B^*)^2\cdot p_A-\dot\Omega_B\cdot p_A)&\quad\text{by P3 applied to the first term in (2)} \\ &\quad-(2\cdot S_N^*+\Omega_N^*)\cdot\delta v_N+V_N^*\cdot(2\cdot\delta s_N+\delta\omega_N) \\ &\quad+(\times S_N^*\cdot r_N^{*B}+S_N^*\cdot R_N^{*B})\cdot\delta S_N^*-S_N^{*2}\cdot\delta r_N^B \\ &\quad+C_B^{*N}\cdot(\delta\dot w_B+(\times\Omega_B^*\cdot p_A+\Omega_B^*\cdot P_A)\cdot\delta\omega_B) \\ &\quad+\textcolor{gray}{\delta g_{mN}} \\ &=\times C_B^{*N}\cdot(\dot w_B^*-(\Omega_B^*)^2\cdot p_A-\dot\Omega_B\cdot p_A)\cdot\delta\phi \\ &\quad-(2\cdot S_N^*+\Omega_N^*)\cdot\delta v_N+V_N^*\cdot(2\cdot\delta s_N+\delta\omega_N) \\ &\quad+(\times S_N^*\cdot r_N^{*B}+S_N^*\cdot R_N^{*B})\cdot\delta S_N^*-S_N^{*2}\cdot\delta r_N^B \\ &\quad+C_B^{*N}\cdot(\delta\dot w_B+(\times\Omega_B^*\cdot p_A+\Omega_B^*\cdot P_A)\cdot\delta\omega_B) \\ &\quad+\textcolor{gray}{\delta g_{mN}} \end{aligned}$

$r_N^B=\begin{bmatrix} x_N \\ y_N \\ z_N \end{bmatrix}=C_I^N\cdot\begin{bmatrix} x \\ y \\ z \end{bmatrix}$
- $x=(r_{\lambda}+h)\cdot\cos\varphi\cdot\cos\Lambda,\quad r_{\lambda}=\dfrac{a}{(1-e^2\cdot\sin^2\varphi)^{1/2}}$,<br>
- $y=(r_{\lambda}+h)\cdot\cos\varphi\cdot\sin\Lambda$,<br>
- $z=(r_{\lambda}\cdot(1-e^2)+h)\cdot\sin\varphi$

$ $
- $x_N=-e^2\cdot r_{\lambda}\cdot\cos\varphi\sin\varphi$
- $y_N=0$
- $z_N=e^2\cdot r_{\lambda}\cdot\sin^2\varphi-r_{\lambda}-h$

$r_{\lambda}=a\cdot e^2\cdot\varphi-2/3\cdot a\cdot e^2\cdot\varphi^3+3/2\cdot a\cdot e^4\cdot\varphi^3+O(\varphi^5)\quad\text{as}\quad\varphi\rightarrow0$

```python
diff(r_lambda.series(phi, 0, 6).expand(), phi)
```

$r_{\varphi}=3\cdot a\cdot e^2\cdot\varphi-3\cdot a\cdot e^4\cdot\varphi-2\cdot a\cdot e^2\cdot\varphi^3 + 19/2\cdot a\cdot e^4\cdot\varphi^3-15/2\cdot a\cdot e^6\cdot\varphi^3+O(\varphi^5)\quad\text{as}\quad\varphi\rightarrow0$

```python
diff(r_phi.series(phi, 0, 6).expand(), phi)
```

$\begin{aligned}
&\tfrac{\partial x_N}{\partial\varphi}=O(\textcolor{red}{e^2})\quad\text{as}\quad\textcolor{red}{e^2}\rightarrow0, \\
&\tfrac{\partial x_N}{\partial\Lambda}=0, \\
&\tfrac{\partial x_N}{\partial h}=0 \\
\\
&\tfrac{\partial y_N}{\partial\varphi}=0, \\
&\tfrac{\partial y_N}{\partial\Lambda}=0, \\
&\tfrac{\partial y_N}{\partial h}=0 \\
\\
&\tfrac{\partial z_N}{\partial\varphi}=O(\textcolor{red}{e^2})\quad\text{as}\quad\textcolor{red}{e^2}\rightarrow0, \\
&\tfrac{\partial z_N}{\partial\Lambda}=0, \\
&\tfrac{\partial z_N}{\partial h}=-1|\textcolor{blue}{\cdot(-1)} \end{aligned}$

$\delta r_N^B=\begin{bmatrix} \delta x_N \\ \delta y_N \\ \delta z_N \end{bmatrix}\doteq\dfrac{\partial(x_N,y_N,z_N)}{\partial(\varphi,\Lambda,h)}\bigg|_{\begin{array}{l} \scriptstyle\varphi=\varphi^*, \\ \scriptstyle\Lambda=\Lambda^*, \\ \scriptstyle h=h^* \end{array}}\cdot\begin{bmatrix} \delta\varphi|\textcolor{blue}{\delta S} \\ \delta\lambda|\textcolor{blue}{\delta L} \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}=\begin{bmatrix} 0 \\ 0 \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}$

---

If $g_{mN}^*\not=g_{mN}$ case<br>
$g_m(r^{*A})\approx\dfrac{g_0\cdot a^2}{|r^{*A}|^3}\cdot r^{*A}\ (g_0\cdot a^2=GM),\quad r^{*A}=r^{*A}+C_B^{*I}\cdot p_A$

$\begin{aligned} g_{mN}^*&=C_I^{*N}\cdot g_m(r^{*A}) \\ &\approx\dfrac{GM}{|r^{*A}|^3}\cdot C_I^{*N}\cdot(r^{*B}+C_B^{*I}\cdot p_A) \\ &=\dfrac{GM}{|r_N^{*A}|^3}\cdot(r_N^{*B}+C_B^{*N}\cdot p_A)=q(r_N^{*A})\cdot r_N^{*A} \end{aligned}$

$\begin{aligned} g_{mN}&=C_I^N\cdot g_m(r^A) \\ &\approx\dfrac{GM}{|r_N^A|^3}\cdot(r_N^B+C_B^N\cdot p_A)=q(r_N^A)\cdot r_N^A \end{aligned}$

$\begin{aligned} \delta g_{mN}&\doteq\delta q\cdot r_N^{*A}+q(r_N^{*A})\cdot\delta r_N^A \\ &=r_N^{*A}\cdot\delta q+q(r_N^{*A})\cdot\delta r_N^A  \end{aligned}$

$\begin{aligned} \delta r_N^A&\doteq\delta r_N^B-\delta\Phi\cdot C_B^{*N}\cdot p_A \\ &=\delta r_N^B+\times C_B^{*N}\cdot p_A\cdot\delta\phi \end{aligned}$

$\delta q\doteq\dfrac{dq}{d|r_N^A|}\bigg|_{r_N^A=r_N^{*A}}\cdot\dfrac{1}{2}\cdot\dfrac{2\cdot(r_N^{*A},\delta r_N^A)}{|r_N^A|}=-3\cdot\dfrac{GM}{|r_N^{*A}|^5}\cdot(r_N^{*A})^T\cdot\delta r_N^A$

$\begin{aligned} \delta g_{mN}&\doteq\left\{-3\cdot\dfrac{GM}{|r_N^{*A}|^5}\cdot r_N^{*A}\cdot(r_N^{*A})^T+\dfrac{GM}{|r_N^A|^3}\right\}\cdot\delta r_N^A \\ &=\dfrac{GM}{|r_N^A|^3}\cdot\left\{I-\dfrac{3\cdot r_N^{*A}\cdot(r_N^{*A})^T}{|r_N^{*A}|^2}\right\}\cdot(\delta r_N^B+\times C_B^{*N}\cdot p_A\cdot\delta\phi) \end{aligned}$

## Position
### - through angles

$\dot\varphi=\dfrac{v_N}{r_{\varphi}+h}$

$\begin{aligned}
&\tfrac{\partial\dot\varphi}{\partial v_N}=\dfrac{1}{r_{\varphi}+h}, \\
&\tfrac{\partial\dot\varphi}{\partial v_E}=0, \\
&\tfrac{\partial\dot\varphi}{\partial v_D}=0, \\
&\tfrac{\partial\dot\varphi}{\partial\varphi}=-\dfrac{3\cdot v_N\cdot r_{\varphi}^2\textcolor{red}{\cdot e^2}\cdot\cos\varphi\cdot\sin\varphi}{(r_{\varphi} + h)^2\cdot r_{\lambda}\cdot (1-e^2)}\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial\dot\varphi}{\partial\lambda}=0, \\
&\tfrac{\partial\dot\varphi}{\partial h}=-\dfrac{v_N}{(r_{\varphi}+h)^2}\bigg|\textcolor{blue}{\cdot(-1)}
\end{aligned}$

$\delta\dot\varphi\doteq\dfrac{\partial\dot\varphi}{\partial(v_N,v_E,v_D,\varphi,\lambda,h)}\Bigg|_{\begin{array}{l} \scriptstyle v_N=v_N^* \\ \scriptstyle v_E=v_E^* \\ \scriptstyle v_D=v_D^* \\ \scriptstyle\varphi=\varphi^*, \\ \scriptstyle\lambda=\lambda^*, \\ \scriptstyle h=h^* \end{array}}\cdot\begin{bmatrix} \delta v_N \\ \delta v_E \\ \delta v_D \\ \delta\varphi|\textcolor{blue}{\delta S} \\ \delta\lambda|\textcolor{blue}{\delta L} \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}=-\dfrac{\partial\omega_E}{\partial(v_N,v_E,v_D,\varphi,\lambda,h)}\Bigg|_{\begin{array}{l} \scriptstyle v_N=v_N^* \\ \scriptstyle v_E=v_E^* \\ \scriptstyle v_D=v_D^* \\ \scriptstyle\varphi=\varphi^*, \\ \scriptstyle\lambda=\lambda^*, \\ \scriptstyle h=h^* \end{array}}\cdot\begin{bmatrix} \delta v_N \\ \delta v_E \\ \delta v_D \\ \delta\varphi|\textcolor{blue}{\delta S} \\ \delta\lambda|\textcolor{blue}{\delta L} \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}$

$\dot\lambda=\dfrac{v_E}{(r_{\lambda}+h)\cdot\cos\varphi}$

$\begin{aligned}
&\tfrac{\partial\dot\lambda}{\partial v_N}=0, \\
&\tfrac{\partial\dot\lambda}{\partial v_E}=\dfrac{1}{(r_{\lambda}+h)\cdot\cos\varphi}, \\
&\tfrac{\partial\dot\lambda}{\partial v_D}=0, \\
&\tfrac{\partial\dot\lambda}{\partial\varphi}=-\dfrac{v_E\cdot r_{\varphi}\textcolor{red}{\cdot e^2}\cdot\sin\varphi}{(r_{\lambda}+h)^2\cdot(1-e^2)}-\dfrac{v_E\cdot\sin\varphi}{(r_{\lambda}+h)\cdot\cos^2\varphi}\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}, \\
&\tfrac{\partial\dot\lambda}{\partial\lambda}=0, \\
&\tfrac{\partial\dot\lambda}{\partial h}=-\dfrac{v_E}{(r_{\lambda}+h)^2\cdot\cos\varphi}\bigg|\textcolor{blue}{\cdot(-1)}
\end{aligned}$

$\delta\dot\lambda\doteq\dfrac{\partial\dot\lambda}{\partial(v_N,v_E,v_D,\varphi,\lambda,h)}\Bigg|_{\begin{array}{l} \scriptstyle v_N=v_N^* \\ \scriptstyle v_E=v_E^* \\ \scriptstyle v_D=v_D^* \\ \scriptstyle\varphi=\varphi^*, \\ \scriptstyle\lambda=\lambda^*, \\ \scriptstyle h=h^* \end{array}}\cdot\begin{bmatrix} \delta v_N \\ \delta v_E \\ \delta v_D \\ \delta\varphi|\textcolor{blue}{\delta S} \\ \delta\lambda|\textcolor{blue}{\delta L} \\ \delta h|\textcolor{blue}{\delta H} \end{bmatrix}$

$\dot h=v_D$

$\delta\dot h=\delta v_D$

### - through arc lengths

$\delta S=\delta\varphi\cdot(r_{\varphi}+h)$

$\begin{aligned} \delta\dot S&=\delta\dot\varphi\cdot(r_{\varphi}+h)+\delta\varphi\cdot(\dot r_{\varphi}+\dot h) \\ &=\delta\dot\varphi\cdot(r_{\varphi}+h)+v_D\bigg|\textcolor{blue}{\cdot\dfrac{1}{r_{\varphi}+h}}\cdot\delta\varphi|\textcolor{blue}{\delta S}+O(\textcolor{red}{e^2})\quad\text{as}\quad\textcolor{red}{e^2}\rightarrow0 \end{aligned}$

$\delta L=\delta\lambda\cdot\cos\varphi\cdot(r_{\lambda}+h)$

$\begin{aligned} \delta\dot L&=\delta\dot\lambda\cdot\cos\varphi\cdot(r_{\lambda}+h)-\delta\lambda\cdot\sin\varphi\cdot(r_{\lambda}+h)\cdot\dot\varphi+\delta\lambda\cdot\cos\varphi\cdot(\dot r_{\lambda}+\dot h) \\ &=\delta\dot\lambda\cdot\cos\varphi\cdot(r_{\lambda}+h)+\left\{-\dfrac{v_N\cdot(r_{\lambda}+h)\cdot\sin\varphi}{r_{\varphi}+h}+v_D\cdot\cos\varphi\right\}\bigg|\textcolor{blue}{\cdot\dfrac{1}{(r_{\lambda}+h)\cdot\cos\varphi}}\cdot\delta\lambda|\textcolor{blue}{\delta L}+O(\textcolor{red}{e^2})\quad\text{as}\quad\textcolor{red}{e^2}\rightarrow0 \end{aligned}$

$\delta H=-\delta h$

$\delta\dot H=-\delta\dot h$