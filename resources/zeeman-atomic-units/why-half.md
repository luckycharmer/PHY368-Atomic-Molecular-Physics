# Why is the Larmor shift $eB/(2m_e)$?

**PHY368 L10 companion | Dr Junaid Ali**

Adapted from the student companion handout added to Google Drive on 22 October 2026, with the sign, weak-field and atomic-unit clarifications below.

For a bound isotropic harmonic oscillator in a weak uniform magnetic field,

$$\omega_\pm\approx\omega_0\pm\Omega_L,\qquad
\Omega_L=\frac{eB}{2m_e}.$$

The $2m_e$ denominator does not mean the electron's mass has doubled. It means half the cyclotron angular frequency.

## 1. Factorise the frequency equation

The determinant gives

$$\omega^2-\omega_0^2=\pm\frac{eB}{m_e}\omega.$$

Write the left-hand side as $(\omega-\omega_0)(\omega+\omega_0)$. For a small shift, $\omega+\omega_0\approx2\omega_0$ and $\omega\approx\omega_0$ on the right:

$$(\omega-\omega_0)\,2\omega_0\approx
\pm\frac{eB}{m_e}\omega_0.$$

Thus

$$\omega-\omega_0\approx\pm\frac{eB}{2m_e}.$$

The factor of two comes from differentiating a squared frequency, or equivalently from $\omega+\omega_0\approx2\omega_0$.

## 2. Use a rotating frame

To first order in $B$, choose a frame rotating with angular velocity $\boldsymbol\Omega=+e\mathbf B/(2m_e)$. The Coriolis force $2m_e\mathbf v'\times\boldsymbol\Omega$ cancels the velocity-dependent magnetic force $-e\mathbf v'\times\mathbf B$. Remaining terms are of order $B^2$.

The transverse motion is approximately unchanged in that frame. Returning to the laboratory adds or subtracts the frame rotation. The factor of two comes from the Coriolis term.

This is a first-order argument: the rotating-frame motion is not exactly the zero-field motion at arbitrary $B$.

## 3. Use the orbital magnetic moment

For an electron moving around a circle, the current magnitude is $ev/(2\pi r)$ and the moment magnitude is $evr/2$. The **vector** relation includes the electron's negative charge:

$$\boldsymbol\mu=-\frac{e}{2m_e}\mathbf L.$$

Therefore

$$U=-\boldsymbol\mu\cdot\mathbf B=
\frac{eB}{2m_e}L_z.$$

The gyromagnetic ratio gives the orbital precession magnitude $eB/(2m_e)$. With $L_z=m_l\hbar$, the level shift is $m_l\mu_BB$; an adjacent allowed change gives a photon-energy shift of magnitude $\mu_BB=\hbar\Omega_L$.

Here $m_l=-l,\ldots,l$; the values $-1,0,+1$ specifically describe $l=1$, while the dipole **change** is $0,\pm1$.

## Practical checks

| Quantity | Approximate value at $1.00\ \mathrm T$ |
|---|---|
| Larmor shift $\Omega_L/(2\pi)$ | $14.0\ \mathrm{GHz}$ |
| Free-electron cyclotron frequency $eB/(2\pi m_e)$ | $28.0\ \mathrm{GHz}$ |
| $\Omega_L/\omega_0$ for a $600\ \mathrm{nm}$ line | $2.80\times10^{-5}$ |
| Energy $\mu_BB$ | $5.79\times10^{-5}\ \mathrm{eV}$ |

In Hartree atomic units, $\mu_B=1/2$ and $\Omega_{L,\mathrm{au}}=B_{\mathrm{au}}/2$. One tesla must first be divided by $B_0\approx2.35\times10^5\ \mathrm T$.

## Determinant sign check

$$(-2i\omega\Omega_L)(2i\omega\Omega_L)=+4\omega^2\Omega_L^2.$$

The determinant **subtracts** that product:

$$(\omega_0^2-\omega^2)^2-4\omega^2\Omega_L^2=0.$$

## Self-check

1. At $0.50\ \mathrm T$, find the one-sided $\pi$–$\sigma$ spacing.
2. Explain why the bound-electron shift is half the free-electron cyclotron frequency.
3. Verify that $\mu_B(1\ \mathrm T)/h\approx14.0\ \mathrm{GHz}$.

The source companion includes answers: 1. Approximately $7.00\ \mathrm{GHz}$. 2. Expand the squared-frequency equation about $\omega_0$ as above. 3. Divide $9.274\times10^{-24}\ \mathrm J$ by $6.626\times10^{-34}\ \mathrm{J\,s}$.

[Lecture](../../lectures/10-normal-zeeman.md) · [Student resources](README.md)
