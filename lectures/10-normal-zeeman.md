# Lecture 10 — The Zeeman effect and atomic units

**PHY368 — Atomic and Molecular Physics | Dr Junaid Ali | COMSATS University Islamabad**

**Status: developed.** Updated from the current Google Drive L10 student materials on 22 October 2026. This page follows the delivered lecture; the course roadmap retains its original planning sequence.

**Central question:** How can a magnetic field change the light emitted by a bound electron, and how does the splitting reveal its charge-to-mass ratio?

[Student downloads and learning sequence](../resources/zeeman-atomic-units/README.md) · [Why the factor 1/2?](../resources/zeeman-atomic-units/why-half.md) · [Scientific clarifications](../resources/zeeman-atomic-units/clarifications.md)

## Outcomes

1. Derive the three normal-mode frequencies from the Lorentz-force equation.
2. Predict the lines and polarisation observed along and across the field.
3. Calculate frequency and wavelength spacings and infer $e/m_e$.
4. Relate the spacing to a Fabry–Perot etalon's free spectral range.
5. Use the Bohr radius, hartree and Bohr magneton with consistent units.

## Model and assumptions

An electron of charge $-e$, with $e>0$, is bound by an isotropic harmonic restoring force. Take $\mathbf B=B\hat{\mathbf z}$ with $B>0$. Neglect damping when finding the normal-mode frequencies. This classical model describes the orbital, normal Zeeman pattern; it does not describe general spin-dependent splitting.

$$m_e\ddot{\mathbf r}=-m_e\omega_0^2\mathbf r-e\dot{\mathbf r}\times\mathbf B,\qquad
\Omega_L=\frac{eB}{2m_e}.$$

The magnetic force does no work. The restoring force can still exchange kinetic and potential energy.

## Derivation

Resolve the cross product:

$$\ddot x+2\Omega_L\dot y+\omega_0^2x=0,\qquad
\ddot y-2\Omega_L\dot x+\omega_0^2y=0,\qquad
\ddot z+\omega_0^2z=0.$$

The $z$ mode remains at $\omega_0$. For the transverse modes, substitute $(x,y)=\operatorname{Re}[(X,Y)e^{-i\omega t}]$:

$$
\begin{pmatrix}
\omega_0^2-\omega^2 & -2i\omega\Omega_L\\
2i\omega\Omega_L & \omega_0^2-\omega^2
\end{pmatrix}
\begin{pmatrix}X\\Y\end{pmatrix}=0.
$$

A nonzero solution requires

$$(\omega_0^2-\omega^2)^2-4\omega^2\Omega_L^2=0,$$

or

$$(\omega^2+2\Omega_L\omega-\omega_0^2)
(\omega^2-2\Omega_L\omega-\omega_0^2)=0.$$

The positive roots are

$$\omega_\pm=\sqrt{\omega_0^2+\Omega_L^2}\pm\Omega_L
\approx\omega_0\pm\Omega_L\quad(\Omega_L\ll\omega_0).$$

The approximation drops a common shift of order $B^2$. The exact roots belong to this harmonic-oscillator model; they are not a universal formula for atomic quadratic Zeeman shifts.

For an observer on the $+z$ axis looking towards the origin:

| Mode | Complex amplitudes | Real motion | Frequency |
|---|---|---|---|
| Along the field | $(0,0,1)$ | Linear along $z$ | $\omega_0$ |
| Clockwise | $(1,-i,0)$ | $(\cos\omega t,-\sin\omega t,0)$ | $\omega_-$ |
| Anticlockwise | $(1,i,0)$ | $(\cos\omega t,\sin\omega t,0)$ | $\omega_+$ |

A general trajectory is a superposition of these modes.

## Lines and polarisation

Assume the relevant modes are excited and the components are resolved.

| Viewing direction | Components observed | Polarisation |
|---|---|---|
| Perpendicular to $\mathbf B$ | $\pi$ and two $\sigma$ components | $\pi$: linear parallel to $\mathbf B$; $\sigma$: linear perpendicular to $\mathbf B$ |
| Along $\mathbf B$ | Two $\sigma$ components | Opposite circular polarisations; no $\pi$ component |

The $\pi$ dipole oscillates along the field and radiates no light along its own axis. At intermediate angles, the $\sigma$ components are generally elliptically polarised. Relative brightness also depends on excitation, populations and observation geometry.

## Worked numerical example

For $B=1.00\ \mathrm T$ and $\lambda_0=600\ \mathrm{nm}$:

$$\Omega_L\approx8.79\times10^{10}\ \mathrm{rad\,s^{-1}},\qquad
\Delta\nu=\frac{\Omega_L}{2\pi}\approx14.0\ \mathrm{GHz}.$$

Here $\Delta\nu$ is the **one-sided $\pi$–$\sigma$ spacing**. The $\sigma$–$\sigma$ separation is $2\Delta\nu\approx28.0\ \mathrm{GHz}$.

$$\omega_0=\frac{2\pi c}{\lambda_0}\approx3.14\times10^{15}\ \mathrm{rad\,s^{-1}},\qquad
\frac{\Omega_L}{\omega_0}\approx2.80\times10^{-5}.$$

The weak-field approximation is excellent for this model.

$$|\delta\lambda|\approx\frac{\lambda_0^2}{c}\Delta\nu
\approx0.0168\ \mathrm{nm}.$$

Higher frequency means shorter wavelength: the signed relation is $\delta\lambda\approx-\lambda_0^2\delta\nu/c$.

For illustrative data $\Delta\nu=11.2\ \mathrm{GHz}$ at $B=0.80\ \mathrm T$:

$$\frac{e}{m_e}=\frac{4\pi\Delta\nu}{B}\approx1.76\times10^{11}\ \mathrm{C\,kg^{-1}}.$$

## Etalon observation

For a near-normal-incidence, air-spaced etalon of gap $d$, neglecting dispersion,

$$2d=N\lambda,\qquad \mathrm{FSR}\approx\frac{c}{2d}.$$

At $d=5.0\ \mathrm{mm}$ the FSR is approximately $30.0\ \mathrm{GHz}$. At $B=0.50\ \mathrm T$, the $\pi$–$\sigma$ spacing is approximately $7.00\ \mathrm{GHz}$, or $0.233$ FSR. The FSR determines order spacing; the finesse determines peak width and therefore whether the splitting is resolved.

## Atomic units

Hartree atomic units set $\hbar=m_e=e=4\pi\epsilon_0=1$ numerically.

| Quantity | Definition | Approximate SI value |
|---|---|---|
| Bohr radius | $a_0=4\pi\epsilon_0\hbar^2/(m_e e^2)$ | $5.29\times10^{-11}\ \mathrm m$ |
| Hartree | $E_h=e^2/(4\pi\epsilon_0 a_0)$ | $27.2\ \mathrm{eV}$ |
| Bohr magneton | $\mu_B=e\hbar/(2m_e)$ | $9.27\times10^{-24}\ \mathrm{J\,T^{-1}}$ |
| Atomic unit of magnetic field | $B_0=\hbar/(e a_0^2)$ | $2.35\times10^5\ \mathrm T$ |

The atomic unit of magnetic moment is $e\hbar/m_e=2\mu_B$; hence $\mu_B=1/2$ in these atomic units.

Use $\Omega_{L,\mathrm{au}}=B_{\mathrm{au}}/2$ only after converting the field. At $1.00\ \mathrm T$, $B_{\mathrm{au}}\approx4.25\times10^{-6}$ and $\Omega_{L,\mathrm{au}}\approx2.13\times10^{-6}$.

For ideal hydrogen with an infinitely massive nucleus, $E_1=-E_h/2$ and the potential energy at $a_0$ is $-E_h$. At $1\ \mathrm T$, $\mu_BB\approx5.79\times10^{-5}\ \mathrm{eV}$, about $4.25\times10^{-6}$ of the hydrogen binding energy.

## Quantum connection

For an orbital contribution, $\delta E=m_l\mu_BB$, where $m_l=-l,\ldots,l$. For emission define $\Delta m=m_{l,\mathrm{upper}}-m_{l,\mathrm{lower}}$. The photon shift is then $\delta\nu=\Delta m\,\mu_BB/h$. The electric-dipole rule $\Delta m=0,\pm1$ gives the three first-order frequency groups. These are not three physical electron orbits. Spin and angular-momentum coupling require the later treatment of the anomalous Zeeman effect.

## Practice and misconception checks

- Sketch the three normal modes and the two observation geometries.
- Derive the determinant, both positive roots and their eigenvectors.
- At $0.50\ \mathrm T$ and $600\ \mathrm{nm}$, calculate both the one-sided spacing and the outer-line separation.
- Explain why magnetic force can alter frequencies while doing no work.
- Explain why an FSR alone does not establish an instrument's resolving capability.
- Distinguish $\Omega_L$ from $\Delta\nu$, and the Bohr magneton from the atomic unit of magnetic moment.

Use the [worksheet, problem set and exit ticket](../resources/zeeman-atomic-units/README.md) for the full exercises.

## Reading and navigation

C. J. Foot, *Atomic Physics* (2005), Sections 1.8, 1.8.1 and 1.9 (printed pp. 13–18), as specified by the Drive lecture pack. Section 2.2.1 supports the subsequent treatment of selection rules. Other course texts: Demtröder; Bransden and Joachain; Thorne.

The links below follow the **repository roadmap**, which differs from the delivered-class sequence. The Drive L10 pack identifies hydrogen transitions and selection rules as the next class topic.

[Previous roadmap topic](09-angular-momentum-spin.md) · [Next roadmap topic](11-anomalous-zeeman.md) · [Course home](../README.md)
