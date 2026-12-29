# Classical Control

**Benchmark CC-v1 · 5 questions · 50 points · 45–60 minutes**

Can a single-joint robot arm turn 1 rad counterclockwise and hold that angle under load?

## Test rig

<p align="center">
  <img src="../../assets/joint-step.gif" width="510" alt="Top view of a robot arm tracking a 1 rad target r, first under load and then unloaded. The blue arc shows the measured angle q. Arrows show motor torque u and load torque d.">
</p>

The rigid joint has inertia $J=1$ kg·m² and viscous damping $b=1$ N·m·s/rad. Positive motor torque $u$ acts counterclockwise and positive load torque $d$ acts clockwise. Ignore gravity and elasticity.

The target angle $r$ and encoder reading $q$ are in radians. The controller uses position error $e=r-q$ and measured angular velocity to request torque $v$.

$$
v=K_p e-K_d\dot q,\qquad K_p=25,\quad K_d=5.
$$

Reset the rig for each question. Unless stated otherwise, start at $q(0)=\dot q(0)=0$ with $u=v$, $d=0$ and a 1 rad step in $r$ at $t=0$.

Show your reasoning and units. Each question awards **4 points for derivation, 3 for explanation and 3 for application**.

## C1 · Model the joint

1. Write the torque balance. Derive the plant $Q(s)/U(s)$ at zero load and the closed-loop maps from $r$ and $d$ to $q$.
2. Explain the signs of the reference and load paths. Why does a reference step cause no derivative kick here?
3. A 1 N·m load appears with the reference step. Find the initial motor torque, net torque and angular acceleration.

<details>
<summary>Concepts &amp; formulas</summary>

- **Torque balance** · $\sum \tau=J\ddot q$ with viscous torque $\tau_b=-b\dot q$.
- **Laplace transforms** · From rest at zero angle, $\dot q\mapsto sQ(s)$ and $\ddot q\mapsto s^2Q(s)$.
- **Superposition** · In $Q=G_rR+G_dD$, set one input to zero to isolate the other path.

</details>

## C2 · Predict the motion

1. Find the unloaded closed-loop poles, natural frequency $\omega_n$ and damping ratio $\zeta$.
2. Compare the steady tracking errors with no load and with a constant 1 N·m load. Explain any offset.
3. Estimate percent overshoot and 2% settling time without load. Use $t_s\approx 4/(\zeta\omega_n)$. Does the joint meet both limits of 10% and 1.5 s?

<details>
<summary>Concepts &amp; formulas</summary>

- **Second-order poles** · Match the monic denominator to $s^2+2\zeta\omega_n s+\omega_n^2$.
- **Final value theorem** · $e_\infty=\lim_{s\to 0}sE(s)$ if all poles of $sE(s)$ lie in the open left half-plane.
- **Percent overshoot** · For a standard underdamped second-order step response, use $100\exp(-\pi\zeta/\sqrt{1-\zeta^2})$.

</details>

## C3 · Remove the offset

Add $K_i z$ to $v$, where $\dot z=e$ and $z(0)=0$. Take $K_i>0$.

1. Derive the characteristic polynomial and use Routh–Hurwitz to find the full stable range of $K_i$.
2. Where does the root locus cross the imaginary axis at the upper limit? What happens to the pair as the gain increases further?
3. Choose between $K_i=30$ and $K_i=180$. Justify the choice and predict the steady error under a constant 1 N·m load.

<details>
<summary>Concepts &amp; formulas</summary>

- **Integral action** · $Z(s)=E(s)/s$ when $z(0)=0$.
- **Routh–Hurwitz** · A cubic $p(s)=s^3+a_2s^2+a_1s+a_0$ is stable exactly when all coefficients are positive and $a_2a_1>a_0$.
- **Imaginary-axis crossing** · For a conjugate pair, solve $p(j\omega)=0$ with $\omega>0$.

</details>

## C4 · Budget the encoder delay

Return to PD control. A single delay $\tau$ affects both position and velocity feedback. The reference path has no delay.

1. Derive the undelayed loop transfer function. Find its gain crossover frequency and phase margin.
2. Explain how a pure delay changes the magnitude, crossover frequency and phase at crossover.
3. The joint needs at least 45° of phase margin. Find the maximum delay. Test a 20 ms link and a 60 ms link against this requirement.

<details>
<summary>Concepts &amp; formulas</summary>

- **Gain crossover** · $\lvert L(j\omega_c)\rvert=1$.
- **Phase margin** · $\phi_m=\pi+\angle L(j\omega_c)$ using unwrapped phase in radians.
- **Pure delay** · $L_\tau(j\omega)=L(j\omega)e^{-j\omega\tau}$ with $\tau$ in seconds.

</details>

## C5 · Release a blocked joint

Use $v=K_p e+K_i z-K_d\dot q$ with $\dot z=e$. The motor clips $v$ to give $u$ between −10 and 10 N·m.

1. Choose all three gains for unsaturated poles at $-2$ and $-4\pm3j$. Show the coefficient match.
2. A stop holds $q=\dot q=0$ for 0.40 s with $r=1$ and $z(0)=0$. Explain what happens to $z$ with ordinary integration and with conditional integration, which freezes $z$ whenever $(v-u)e>0$.
3. The stop releases exactly when $r$ returns to zero. Find the requested and delivered torque immediately after release for each policy. Which avoids a kick?

<details>
<summary>Concepts &amp; formulas</summary>

- **Pole placement** · For desired poles $p_k$, match the monic characteristic polynomial to $\prod_{k=1}^{3}(s-p_k)$.
- **Integral windup** · While integration is enabled, $\Delta z=\int_{t_1}^{t_2} e(t)\,dt$ even if the motor saturates.
- **Torque limits** · $u=\min(u_{\max},\max(u_{\min},v))$.

</details>

[Grade your attempt](../README.md#take-the-assessment)
