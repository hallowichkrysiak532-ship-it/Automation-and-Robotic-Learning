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

## C2 · Predict the motion

1. Find the unloaded closed-loop poles, natural frequency $\omega_n$ and damping ratio $\zeta$.
2. Compare the steady tracking errors with no load and with a constant 1 N·m load. Explain any offset.
3. Estimate percent overshoot and 2% settling time without load. Use $t_s\approx 4/(\zeta\omega_n)$. Does the joint meet both limits of 10% and 1.5 s?

## C3 · Remove the offset

Add $K_i z$ to $v$, where $\dot z=e$ and $z(0)=0$. Take $K_i>0$.

1. Derive the characteristic polynomial and use Routh–Hurwitz to find the full stable range of $K_i$.
2. Where does the root locus cross the imaginary axis at the upper limit? What happens to the pair as the gain increases further?
3. Choose between $K_i=30$ and $K_i=180$. Justify the choice and predict the steady error under a constant 1 N·m load.

## C4 · Budget the encoder delay

Return to PD control. A single delay $\tau$ affects both position and velocity feedback. The reference path has no delay.

1. Derive the undelayed loop transfer function. Find its gain crossover frequency and phase margin.
2. Explain how a pure delay changes the magnitude, crossover frequency and phase at crossover.
3. The joint needs at least 45° of phase margin. Find the maximum delay. Test a 20 ms link and a 60 ms link against this requirement.

## C5 · Release a blocked joint

Use $v=K_p e+K_i z-K_d\dot q$ with $\dot z=e$. The motor clips $v$ to give $u$ between −10 and 10 N·m.

1. Choose all three gains for unsaturated poles at $-2$ and $-4\pm3j$. Show the coefficient match.
2. A stop holds $q=\dot q=0$ for 0.40 s with $r=1$ and $z(0)=0$. Explain what happens to $z$ with ordinary integration and with conditional integration, which freezes $z$ whenever $(v-u)e>0$.
3. The stop releases exactly when $r$ returns to zero. Find the requested and delivered torque immediately after release for each policy. Which avoids a kick?

[Grade your attempt](../README.md#take-the-assessment)
