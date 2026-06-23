# Navigation

## Kinematic equation of motion of a land vehicle

$r^B=C_E^I\cdot r_E^B$,

$\begin{aligned} v^B=\dot r^B&=\dot C_E^I\cdot r_E^B+C_E^I\cdot\dot r_E^B \\ &=C_E^I\cdot\Omega_E^{E\rightarrow I}\cdot r_E^B+C_E^I\cdot v_E^B \\ &=C_E^I\cdot\Omega_E^{E\rightarrow I}\cdot(C_E^I)^{-1}\cdot C_E^I\cdot r_E^B+C_E^I\cdot C_N^E\cdot v_N^B \\ &=\Omega_I^{E\rightarrow I}\cdot r^B+C_N^I\cdot v_N^{B}\quad(\text{the property }\Omega_I^{E\rightarrow I}=C_E^I\cdot\Omega_E^{E\rightarrow I}\cdot(C_E^I)^{-1}\text{ is used}) \\ &=S\cdot r^B+C_N^I\cdot v_N\quad(\text{lightweight view}), \end{aligned}$<br>
where:
- $r^B$ is the radius-vector from the center of the Earth to some fixed point of a land vehicle (e.g. the center of the rear wheels axle during turns of a land vehicle using the classical Ackermann scheme), considered as a vector with coordinates in the inertial frame (the superscript $B$ denotes the body);
- $C_E^I$ is the transformation matrix of the Earth-fixed frame into the inertial one ([Coordinate frames, (C.2)](../getting_started/coordinate_frames.md));
- $r_E^B$ is the vector $r^B$ projected onto the axes of the Earth-fixed frame;
- $v^B$ is the velocity of the fixed point of the land vehicle (absolute velocity) with coordinates in the inertial frame;
- $S$ is the skew matrix, corresponding to the angular velocity of the Earth's rotation (relative to the inertial frame) with coordinates in the inertial frame;
- $C_N^I$ is the transformation matrix of the navigation frame into the inertial one, is the inverse matrix of $C_I^N$ ($C_N^I=(C_I^N)^{-1}=(C_I^N)^{T}$, [Coordinate frames, (C.1)](../getting_started/coordinate_frames.md), [Attitude, (A.2), (A.2')](../getting_started/attitude.md));
- $v_N$ is the velocity of the fixed point of the land vehicle (relative velocity) with coordinates in the navigation frame.

## Kinematic equations of motion of an accelerometers unit of a land vehicle

$r^A=r^B+C_B^I\cdot p_B^A$,

$\begin{aligned} v^A=\dot r^A&=\dot r^B+\dot C_B^I\cdot p_B^A \\ &=S\cdot r^B+C_N^I\cdot v_N+C_B^I\cdot\Omega_B^{B\rightarrow I}\cdot p_B^A \\ &=S\cdot r^B+C_N^I\cdot v_N+C_B^I\cdot\Omega_B\cdot p_A\quad(\text{lightweight view}), \end{aligned}$<br>
where:
- $r^A$ is the radius-vector from the center of the Earth to some fixed point of an accelerometers unit (e.g. the geometric center of an accelerometers unit, if it is small), considered as a vector with coordinates in the inertial frame (the superscript $A$ denotes the accelerometers unit);
- $C_B^I$ is the transformation matrix of the body frame into the inertial one ([Attitude, (A.1)](../getting_started/attitude.md));
- $\Omega_B$ is the skew matrix, corresponding to the angular velocity of the land vehicle rotation (relative to the inertial frame) with coordinates in the body frame (it is assumed that this velocity can be measured using an gyroscopes unit);
- $p_A$ is the radius-vector from the fixed point of the land vehicle to the fixed point of the accelerometers unit, considered as a vector with coordinates in the body frame, and defining the position of the accelerometers unit relative to the land vehicle.

$\begin{aligned} a^A=\ddot r^A&=S\cdot\dot r^B+\dot C_N^I\cdot v_N+C_N^I\cdot\dot v_N+\dot C_B^I\cdot\Omega_B\cdot p_A+C_B^I\cdot\dot\Omega_B\cdot p_A \\ &=S\cdot(S\cdot r^B+C_N^I\cdot v_N)+C_N^I\cdot(S_N+\Omega_N)\cdot v_N+C_N^I\cdot\dot v_N+C_B^I\cdot\Omega_B^2\cdot p_A+C_B^I\cdot\dot\Omega_B\cdot p_A \\ &=S^2\cdot r^B+C_N^I\cdot S_N\cdot(C_N^I)^{-1}\cdot C_N^I\cdot v_N+C_N^I\cdot(S_N+\Omega_N)\cdot v_N+C_N^I\cdot\dot v_N+C_B^I\cdot(\Omega_B^2+\dot\Omega_B)\cdot p_A\quad(\text{the property }S=C_N^I\cdot S_N\cdot(C_N^I)^{-1}\text{ is used}) \\ &=S^2\cdot r^B+C_N^I\cdot((2\cdot S_N+\Omega_N)\cdot v_N+\dot v_N)+C_B^I\cdot(\Omega_B^2+\dot\Omega_B)\cdot p_A. \end{aligned}$

On the other hand<br>
$a^A=C_B^I\cdot\dot w_B+g_m(r^A)$,<br>
where:
- $g_m(r^A)$ is the gravitational acceleration due to mass attraction (*important: the centrifugal component is missed despite the fact that the land vehicle is firmly attached to the Earth's surface*) at the point $r^A$;

Thus, we obtain an equation for the velocity of a fixed point of the land vehicle in the navigation frame, which allows us to calculate the velocity using measurements from gyroscopes and accelerometers<br>
$$ dv_N=-(2\cdot S_N+\Omega_N)\cdot v_N\cdot dt+C_B^N\cdot((\dot w_B-\Omega_B^2\cdot p_A)\cdot dt-d\Omega_B\cdot p_A)+C_I^N\cdot(g_m(r^A)-S^2\cdot r^B)\cdot dt \tag{N}$$

Several particular cases for consideration the equation<br>
1. $\varphi=\pi/2$, $h=0$, i.e. the vector $r^B$ is directed along the Earth's axis of rotation towards the North Pole, in this case<br>
$v_N=0,\quad\Omega_B=S_B\ (S_B=C_N^B\cdot S_N\cdot(C_N^B)^{-1}),\quad d\Omega_B=0,\quad S^2\cdot r^B=0$,<br>
therefore<br>
$\begin{aligned} 0&=0+C_B^N\cdot(\dot w_B-S_B^2\cdot p_A)+C_I^N\cdot g_m(r^A) \\ &=C_B^N\cdot(\dot w_B-S_B^2\cdot p_A)+C_B^N\cdot C_I^B\cdot g_m(r^A) \end{aligned}$<br>
i.e.<br>
$\dot w_B=-C_I^B\cdot g_m(r^A)+S_B^2\cdot p_A$ and $a^A=C_B^I\cdot S_B^2\cdot p_A$<br>
which satisfies to the physical point of view.
2. The same as above, only the vector $r^A$ is directed along the Earth's axis of rotation towards the North Pole, in this case<br>
3. $\varphi=0$, $h=0$, the vector $r^B$ lies in the equatorial plane, $v_N=-C_I^N\cdot S\cdot r^B$, i.e. the land vehicle attempts (imaginary) to fix itself relative to the inertial frame, compensating for the rotation of the Earth by moving in the east-west direction along the equator, in this case<br>
$\Omega_N=-S_N,\quad\Omega_B=0,\quad d\Omega_B=0$,<br>
therefore<br>
$\begin{aligned} 0&=-(2\cdot S_N-S_N)\cdot(-C_I^N\cdot S\cdot r^B)+C_B^N\cdot\dot w_B+C_I^N\cdot(g_m(r^A)-S^2\cdot r^B) \\ &=C_I^N\cdot S\cdot(C_I^N)^{-1}\cdot C_I^N\cdot S\cdot r^B+C_B^N\cdot\dot w_B+C_I^N\cdot g_m(r^A)-C_I^N\cdot S^2\cdot r^B\quad(\text{the property }S_N=C_I^N\cdot S\cdot(C_I^N)^{-1}\text{ is used}) \\ &=C_B^N\cdot\dot w_B+C_B^N\cdot C_I^B\cdot g_m(r^A) \end{aligned}$<br>
i.e.<br>
$\dot w_B=-C_I^B\cdot g_m(r^A)$ and $a^A=0$<br>
which seems true from the physical point of view.

The analytical solution of the equation is as follows<br>
$\begin{aligned} v_N&=e^{-\int_0^t(2\cdot S_N+\Omega_N)\cdot du}\cdot v_N(0) \\ &+\int_0^t e^{-\int_0^{t-s}(2\cdot S_N+\Omega_N)\cdot du}\cdot(C_B^N\cdot((\dot w_B-\Omega_B^2\cdot p_A)\cdot ds-d\Omega_B\cdot p_A)+C_I^N\cdot(g_m(r^A)-S^2\cdot r^B)\cdot ds).\end{aligned}$

$g(r^A(0))=C_D^I(0)\cdot\dot w_D(0)$

$\begin{aligned} C_I^N\cdot C_D^I\cdot\dot w_D-C_I^N\cdot g(r^A)&\approx C_I^N\cdot C_D^I\cdot\dot w_D-C_I^N\cdot g(r^A(0)) \\ &=C_I^N\cdot C_D^I\cdot\dot w_D-C_I^N\cdot C_D^I(0)\cdot\dot w_D(0) \\ &=C_I^N\cdot C_D^I(0)\cdot\Delta C_D^I\cdot\dot w_D-C_I^N\cdot C_D^I(0)\cdot\dot w_D(0) \\ &=C_I^N\cdot C_D^I(0)\cdot(\Delta C_D^I\cdot\dot w_D-\dot w_D(0)) \end{aligned}$

---

$v^A=v^B+C_B^I\cdot\Omega_B\cdot p_A\quad\Rightarrow\quad v^B=v^A-C_B^I\cdot\Omega_B\cdot p_A,\quad v^A=\displaystyle\int a^A\cdot dt$;

$v^B=\displaystyle\int(C_B^I\cdot\dot w_B+g(r^A))\cdot dt-C_B^I\cdot\Omega_B\cdot p_A$.


### The calculation approaches

PX4-Autopilot

$v_N(k)=v_N(k-1)+C_B^N(k)\cdot \Delta w_B(k)+\left(\begin{bmatrix} 0 \\ 0 \\ g_m \end{bmatrix}-(2\cdot S_N(k-1)+\Omega_N(k-1))\cdot v_N(k-1)\right)\cdot\Delta t(k)$

<details>
    <summary>c++ implementation:</summary>

- snippet from `PX4-Autopilot/src/modules/ekf2/EKF/ekf.cpp`, v1.17.0
```c++
void Ekf::predictState(const imuSample &imu_delayed) {
    if (std::fabs(_gpos.latitude_rad() - _earth_rate_lat_ref_rad) > math::radians(1.0)) {
        _earth_rate_lat_ref_rad = _gpos.latitude_rad();
        _earth_rate_NED = calcEarthRateNED((float)_earth_rate_lat_ref_rad);
    }

    // apply imu bias corrections
    const Vector3f delta_ang_bias_scaled = getGyroBias() * imu_delayed.delta_ang_dt;
    Vector3f corrected_delta_ang = imu_delayed.delta_ang - delta_ang_bias_scaled;

    // subtract component of angular rate due to earth rotation
    corrected_delta_ang -= _R_to_earth.transpose() * _earth_rate_NED * imu_delayed.delta_ang_dt;

    const Quatf dq(AxisAnglef{corrected_delta_ang});

    // rotate the previous quaternion by the delta quaternion using a quaternion multiplication
    _state.quat_nominal = (_state.quat_nominal * dq).normalized();
    _R_to_earth = Dcmf(_state.quat_nominal);

    // Calculate an earth frame delta velocity
    const Vector3f delta_vel_bias_scaled = getAccelBias() * imu_delayed.delta_vel_dt;
    const Vector3f corrected_delta_vel = imu_delayed.delta_vel - delta_vel_bias_scaled;
    const Vector3f corrected_delta_vel_ef = _R_to_earth * corrected_delta_vel;

    // save the previous value of velocity so we can use trapzoidal integration
    const Vector3f vel_last = _state.vel;

    // calculate the increment in velocity using the current orientation
    _state.vel += corrected_delta_vel_ef;

    // compensate for acceleration due to gravity, Coriolis and transport rate
    const Vector3f gravity_acceleration(0.f, 0.f, CONSTANTS_ONE_G); // simplistic model
    const Vector3f coriolis_acceleration = -2.f * _earth_rate_NED.cross(vel_last);
    const Vector3f transport_rate = -_gpos.computeAngularRateNavFrame(vel_last).cross(vel_last);
    _state.vel += (gravity_acceleration + coriolis_acceleration + transport_rate) * imu_delayed.delta_vel_dt;

    // predict position states via trapezoidal integration of velocity
    _gpos += (vel_last + _state.vel) * imu_delayed.delta_vel_dt * 0.5f;
    _state.pos(2) = -_gpos.altitude();

    // constrain states
    _state.vel = matrix::constrain(_state.vel, -_params.ekf2_vel_lim, _params.ekf2_vel_lim);

    // calculate a filtered horizontal acceleration this are used for manoeuvre detection elsewhere
    _accel_horiz_lpf.update(corrected_delta_vel_ef.xy() / imu_delayed.delta_vel_dt, imu_delayed.delta_vel_dt);
}
```
- snippet from `PX4-Autopilot/src/lib/lat_lon_alt/lat_lon_alt.cpp`, v1.17.0
```c++
Vector3f LatLonAlt::computeAngularRateNavFrame(const Vector3f &v_ned) const {
    double r_n;
    double r_e;
    computeRadiiOfCurvature(_latitude_rad, r_n, r_e);
    return Vector3f(
        v_ned(1) / (static_cast<float>(r_e) + _altitude),
        -v_ned(0) / (static_cast<float>(r_n) + _altitude),
        -v_ned(1) * tanf(_latitude_rad) / (static_cast<float>(r_e) + _altitude)
    );
}
```

</details>

## Kinematic equations of motion of an antenna of a GNSS unit

$r^{GNSS}=r^B+C_B^I\cdot p_{GNSS}\quad\Rightarrow\quad r^B=r^{GNSS}-C_B^I\cdot p_{GNSS}$;

$\begin{aligned} \dot r^{GNSS}&=\dot r^B+\dot C_B^I\cdot p_{GNSS} \\ &=S\cdot r^B+C_N^I\cdot v_N+C_B^I\cdot\Omega_B\cdot p_{GNSS} \\ &=S\cdot(r^{GNSS}-C_B^I\cdot p_{GNSS})+C_N^I\cdot v_N+C_B^I\cdot\Omega_B\cdot p_{GNSS} \\ &=S\cdot r^{GNSS}+C_N^I\cdot v_N+C_B^I\cdot\Omega_B\cdot p_{GNSS}-C_B^I\cdot S_B\cdot(C_B^I)^{-1}\cdot C_B^I\cdot p_{GNSS}\quad(\text{the property }S=C_B^I\cdot S_B\cdot(C_B^I)^{-1}\text{ is used}) \\ &=S\cdot r^{GNSS}+C_N^I\cdot v_N+C_B^I\cdot(\Omega_B-S_B)\cdot p_{GNSS}, \end{aligned}$

$\begin{aligned} v_{N}^{GNSS}&=C_I^N\cdot(\dot r^{GNSS}-S\cdot r^{GNSS}) \\ &=C_I^N\cdot(C_N^I\cdot v_N+C_B^I\cdot(\Omega_B-S_B)\cdot p_{GNSS}) \\ &=v_N+C_B^N\cdot(\Omega_B-S_B)\cdot p_{GNSS} \\ &=v_N+(C_B^N\cdot\Omega_B-C_B^N\cdot(C_B^N)^{-1}\cdot S_N\cdot C_B^N)\cdot p_{GNSS}\quad(\text{the property }S_B=(C_B^N)^{-1}\cdot S_N\cdot C_B^N\text{ is used}) \\ &=v_N+(C_B^N\cdot\Omega_B-S_N\cdot C_B^N)\cdot p_{GNSS}; \end{aligned}$<br>
where:
- ...

Thus, we obtain equation for the velocity of the fixed point of the land vehicle in the navigation frame, which  allows us to calculate the velocity using measurements from gyroscopes and GNSS<br>
$v_N=v_{N}^{GNSS}-C_B^N\cdot(\Omega_B-S_B)\cdot p_{GNSS}$,<br>
or<br>
$v_N=v_{N}^{GNSS}-(C_B^N\cdot\Omega_B-S_N\cdot C_B^N)\cdot p_{GNSS}.$

Let $p_{GNSS}=[a\ b\ c]^T$, then we have<br>
$\begin{bmatrix}v_N \\ v_E \\ v_D\end{bmatrix}=\begin{bmatrix}v_N^{GNSS} \\ v_E^{GNSS} \\ v_D^{GNSS}\end{bmatrix}-\left(\begin{bmatrix}c_{1,1}^{B\rightarrow N} & c_{1,2}^{B\rightarrow N} & c_{1,3}^{B\rightarrow N} \\ c_{2,1}^{B\rightarrow N} & c_{2,2}^{B\rightarrow N} & c_{2,3}^{B\rightarrow N} \\ c_{3,1}^{B\rightarrow N} & c_{3,2}^{B\rightarrow N} & c_{3,3}^{B\rightarrow N}\end{bmatrix}\cdot\begin{bmatrix}0 & -\omega_{zB} & \omega_{yB} \\ \omega_{zB} & 0 & -\omega_{xB} \\ -\omega_{yB} & \omega_{xB} & 0\end{bmatrix}-\begin{bmatrix}0 & -\Omega_E\cdot\sin\varphi & 0 \\ \Omega_E\cdot\sin\varphi & 0 & -\Omega_E\cdot\cos\varphi \\ 0 & \Omega_E\cdot\cos\varphi & 0\end{bmatrix}\cdot\begin{bmatrix}c_{1,1}^{B\rightarrow N} & c_{1,2}^{B\rightarrow N} & c_{1,3}^{B\rightarrow N} \\ c_{2,1}^{B\rightarrow N} & c_{2,2}^{B\rightarrow N} & c_{2,3}^{B\rightarrow N} \\ c_{3,1}^{B\rightarrow N} & c_{3,2}^{B\rightarrow N} & c_{3,3}^{B\rightarrow N}\end{bmatrix}\right)\cdot\begin{bmatrix}a \\ b \\ c\end{bmatrix}$
