# T-Pendulum — Chaotic Motion Simulator

[中文版](README.zh.md)

A 3D interactive simulation of the **T-shaped pendulum** (a variant of the compound double pendulum), built with Three.js. The project demonstrates deterministic chaos through real-time Lagrangian mechanics integrated with RK4.

Two modes are provided:

| Mode | Pivot Location | Description |
|------|---------------|-------------|
| **T-Pendulum** | Golden-ratio offset (≈ 0.382 from one end) | Each rod extends on both sides of its pivot, matching the physical desk-toy form factor |
| **Classic Double Pendulum** | End of each rod | Standard compound double pendulum with rods pivoting at one end |

Both modes share the same generalised equations of motion — only the pivot-offset parameter changes.

## Physics Model

### System Description

Two uniform rigid rods of mass \(m_1, m_2\) and length \(L_1, L_2\).

- **Rod 1** pivots at a fixed support point at fraction \(f\) from its top end.
- **Rod 2** pivots at the bottom end of Rod 1, also at fraction \(f\) from its top end.

The generalised coordinates are \(\theta_1, \theta_2\) — the angles each rod makes with the downward vertical.

### Derived Quantities

| Symbol | Definition | Meaning |
|--------|-----------|---------|
| \(c_i\) | \((0.5 - f) L_i\) | Distance from pivot to centre of mass (positive = below pivot) |
| \(b_1\) | \((1 - f) L_1\) | Distance from Rod 1 pivot to its bottom end (= connection point) |
| \(I_i^{\text{piv}}\) | \(m_i\left(c_i^2 + \frac{L_i^2}{12}\right)\) | Moment of inertia about the pivot (parallel-axis theorem) |

For the **T-pendulum**, \(f = 1 - \varphi \approx 0.382\) where \(\varphi = \frac{1+\sqrt{5}}{2} - 1\) is the golden ratio conjugate.

For the **classic double pendulum**, \(f = 0\).

### Lagrangian

Kinetic energy:

\[
T = \frac{1}{2}A\,\dot\theta_1^2 + \frac{1}{2}B\,\dot\theta_2^2 + C\cos(\theta_1 - \theta_2)\,\dot\theta_1\,\dot\theta_2
\]

Potential energy:

\[
V = -G_1 \cos\theta_1 - G_2 \cos\theta_2
\]

where:

\[
A = I_1^{\text{piv}} + m_2 b_1^2, \qquad
B = I_2^{\text{piv}}, \qquad
C = m_2 b_1 c_2
\]

\[
G_1 = (m_1 c_1 + m_2 b_1)\,g, \qquad
G_2 = m_2 c_2\,g
\]

### Equations of Motion

Applying the Euler–Lagrange equations yields a coupled 2×2 linear system in the angular accelerations \(\ddot\theta_1, \ddot\theta_2\):

\[
\begin{pmatrix} A & C\cos\Delta \\ C\cos\Delta & B \end{pmatrix}
\begin{pmatrix} \ddot\theta_1 \\ \ddot\theta_2 \end{pmatrix}
=
\begin{pmatrix} -C\sin\Delta\;\dot\theta_2^2 - G_1\sin\theta_1 \\
                 C\sin\Delta\;\dot\theta_1^2 - G_2\sin\theta_2 \end{pmatrix}
\]

where \(\Delta = \theta_1 - \theta_2\). Solved via Cramer's rule:

\[
\det = AB - C^2\cos^2\Delta
\]

\[
\ddot\theta_1 = \frac{B\,F_1 - C\cos\Delta\,F_2}{\det}, \qquad
\ddot\theta_2 = \frac{A\,F_2 - C\cos\Delta\,F_1}{\det}
\]

### Numerical Integration

The 4th-order Runge–Kutta (RK4) method advances the state vector \((\theta_1, \theta_2, \dot\theta_1, \dot\theta_2)\) at a fixed time step of 0.5 ms, with multiple sub-steps per animation frame to decouple simulation accuracy from frame rate.

## Running

```bash
npm install
npm run dev       # development server with hot reload
npm run build     # production build → dist/
npm run preview   # preview production build
```

## Features

- Real-time 3D visualisation with Three.js
- OrbitControls — drag to rotate, scroll to zoom, right-click to pan
- Switchable T-pendulum / classic double-pendulum mode
- Adjustable initial angles θ₁, θ₂
- Simulation speed control (0.1× – 3×)
- Play / Pause / Reset
- Trail visualisation tracking the bottom tip of Rod 2

## License

MIT
