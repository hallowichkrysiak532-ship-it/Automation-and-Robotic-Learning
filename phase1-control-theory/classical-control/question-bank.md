# Classical Control · Question bank

For the [AI Examiner](../assessment.md). Learners should start with the [fixed paper](README.md).

<details>
<summary>CC-v1 scoring key · 10 points per question</summary>

Award one point per check unless marked otherwise. The numbers below apply only to CC-v1.

### C1 · Modeling

- **4** · $J\ddot q+b\dot q=u-d$, plant $1/[s(s+1)]$, reference map $25/(s^2+6s+25)$, load map $-1/(s^2+6s+25)$.
- **3** · A positive command increases torque. The load subtracts torque. The derivative acts on measured motion, so a reference jump adds no impulse.
- **3** · Initial motor torque 25 N·m, net torque 24 N·m, acceleration 24 rad/s².

### C2 · Time response

- **4** · Poles $-3\pm4j$ (2), $\omega_n=5$ rad/s, $\zeta=0.6$.
- **3** · Unloaded error 0, loaded error 0.04 rad. At rest, $K_p e$ must balance the load.
- **3** · Overshoot 9.48%, estimated settling time 1.33 s, both within limits.

### C3 · Stability

- **4** · $s^3+6s^2+25s+K_i$, Routh first column $1,6,(150-K_i)/6,K_i$, positivity test, strict range $0<K_i<150$.
- **3** · At 150 the auxiliary polynomial gives $s=\pm5j$ (2). Two roots move into the right half-plane above 150.
- **3** · 30 is stable, 180 is unstable, integral action gives zero steady error at 30.

### C4 · Delay

- **4** · $L=(25+5s)/[s(s+1)]$, unity-gain equation $\omega^4-24\omega^2-625=0$, $\omega_c=6.303$ rad/s, phase margin 60.59°.
- **3** · A pure delay has unit magnitude, leaves crossover fixed and subtracts $\omega_c\tau$ radians of phase there.
- **3** · Budget 43.17 ms, 20 ms passes (53.37°), 60 ms misses the requirement (38.92°). Missing the margin target alone does not imply instability.

### C5 · Saturation

- **4** · Match $s^3+(1+K_d)s^2+K_p s+K_i$ to $s^3+10s^2+41s+50$, giving $K_p=41$, $K_i=50$, $K_d=9$.
- **3** · The motor saturates immediately. Ordinary integration accumulates 0.40 rad·s. Conditional integration freezes at zero because the positive error drives further saturation.
- **3** · On release $(v,u)=(20,10)$ N·m with ordinary integration and $(0,0)$ with conditional integration. The latter avoids a kick.

</details>

## Generate a retest

Use the same physics, parts and difficulty as CC-v1. Choose one row for all requested skills. Use $D$ as the opposing load where specified.

| Rig | $J$ | $b$ | $K_p$ | $K_d$ | $D$ (N·m) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wrist | 0.5 | 1 | 18 | 3 | 0.90 |
| Camera gimbal | 0.25 | 0.5 | 16 | 1.5 | 0.48 |
| Turntable | 2 | 2 | 32 | 7 | 1.60 |

For more variants choose a factor $f$ from 0.8 to 1.2. Multiply $b$ and $K_d$ by $f$ and $K_p$ by $f^2$. This preserves the damping ratio. Give the resulting values in the question. Avoid any combination of rig, parameters and task already in the report.

Preserve the first two skills in each question (4 + 3 points) and recalculate their checks for the new rig. Change the application to probe the learner's mistake. Use three one-point checks. On later attempts, swap a known and an unknown or change the decision. Check that the solution is unique.

| ID | New application | Checks |
| --- | --- | --- |
| C1 | An unknown load replaces $D$. Give an initial acceleration between 50% and 80% of the unloaded value. | Infer motor torque, net torque and load. |
| C2 | Give two pairs of overshoot and settling limits. Choose them so exactly one pair is met. | Compute overshoot, estimate settling time, select the feasible pair. |
| C3 | Give two positive gains, one on each side of the stability boundary. Ask how much the lower one can increase. | Classify each gain and find the increase to marginal stability. |
| C4 | Give a measured phase margin after a pure delay. Pick a margin between 25° and the nominal value, away from 45°. | Infer delay, test the 45° requirement and compute the time to add or remove to reach 45°. |
| C5 | Specify poles at $-a,-4\pm3j$ with a chosen $a$ between 1 and 3. Set the torque limit to ±5 N·m and make the hold time unknown. | Find the shortest hold that reaches the limit on release, the delivered torque then and the torque with conditional integration. |

### Check before issuing

Write $B=b+K_d$. The PD denominator is $Js^2+Bs+K_p$. The integral gain boundary is $BK_p/J$. Find crossover from $J^2\omega^4+(b^2-K_d^2)\omega^2-K_p^2=0$. For C4, use radians in $\tau=(\phi_{\mathrm{nominal}}-\phi_{\mathrm{measured}})/\omega_c$.

For C5, design fresh gains by matching $J(s+a)(s^2+8s+25)$. Confirm the initial command exceeds the limit and that ordinary integration reaches it on release at $5/K_i$ seconds for a 1 rad step.

## Review by skill

These are original questions. Use the linked *Feedback Systems* readings for practice.

| ID | Second edition |
| --- | --- |
| C1 | [Motor drive, Ex. 3.7](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-modeling_24Jul2020.pdf#page=47) · [Feedback paths, Ex. 9.10](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-xferfcns_24Jul2020.pdf#page=44) |
| C2 | [Performance specifications, Ex. 12.13](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-loopsyn_24Jul2020.pdf#page=34) |
| C3 | [Stability, Ch. 5](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-dynamics_24Jul2020.pdf#page=15) · [Root locus, Ex. 12.15–16](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-loopsyn_24Jul2020.pdf#page=34) |
| C4 | [Stability margins, §10.3](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-loopanal_24Jul2020.pdf#page=15) |
| C5 | [Integral windup, §11.4](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-pid_24Jul2020.pdf#page=16) · [Ex. 11.9–10](https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-pid_24Jul2020.pdf#page=26) |
