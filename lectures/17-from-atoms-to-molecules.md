# Lecture 17 — From atoms to molecules

**PHY368 — Atomic and Molecular Physics | Dr Junaid Ali | COMSATS University Islamabad**

**Status: developed.** Based on the R6 student materials on Born–Oppenheimer separation and linear combination of atomic orbitals (LCAO). This page follows the delivered-class sequence. The [course roadmap](../course-roadmap.md) records the original planning sequence.

**Central question:** How can one electron bind two protons, and how can a fixed-nuclei calculation predict whether a bond forms?

[Episode 17 chapter (PDF)](../resources/qbook-l17/PHY368_Episode17_From_Atoms_to_Molecules_BO_LCAO.pdf) · [H₂⁺ workbook (PDF)](../resources/qbook-l17/qbook_L17_H2plus_Workbook.pdf) · [Lecture slides (R6 PPTX)](../resources/qbook-l17/PHY368_L17_From_Atoms_to_Molecules_BO_LCAO_R6_120MIN_UNDERGRAD_DEFINE_FIRST.pptx)

## Outcomes

1. Identify the kinetic and Coulomb terms for the two protons and one electron in H₂⁺.
2. Explain why fixing the proton separation first gives an electronic energy curve for nuclear motion.
3. Construct and normalize the bonding and antibonding combinations of hydrogen $1s$ orbitals.
4. Derive the two LCAO energies with a nonzero orbital overlap.
5. Distinguish the equilibrium distance, the potential-well depth, and the dissociation energy from the lowest vibrational state.

## Model and assumptions

Let $R$ be the proton–proton separation and $r_A$ and $r_B$ the distances from the electron to protons A and B. Write $C=e^2/(4\pi\epsilon_0)$ for the positive Coulomb coefficient, $\hbar$ for the reduced Planck constant, $m_e$ for the electron mass, and $\nabla_e^2$ for the electron-coordinate Laplacian.

In the Born–Oppenheimer approximation, solve the electronic problem at each fixed $R$. The lecture's electronic Hamiltonian $\hat H_e$ contains the electron kinetic energy and both electron–proton attractions. With $\epsilon_e(R)$ the resulting electronic energy, the potential $U(R)$ for nuclear motion is

$$
\hat H_e(R)=-\frac{\hbar^2}{2m_e}\nabla_e^2-\frac{C}{r_A}-\frac{C}{r_B},
\qquad U(R)=\epsilon_e(R)+\frac{C}{R}.
$$

The equilibrium separation $R_e$ is at the potential minimum. The well depth is $D_e=U(\infty)-U(R_e)$, where $U(\infty)$ is the separated H($1s$) + p threshold. The dissociation energy from the lowest vibrational level is $D_0=D_e-E_{\mathrm{ZPE}}$, where $E_{\mathrm{ZPE}}$ is the zero-point energy above the minimum.

## Derivation

Use real, normalized hydrogen $1s$ orbitals $\phi_A$ and $\phi_B$ centred on the respective protons. Let $S=\langle\phi_A|\phi_B\rangle$ be their dimensionless overlap. Under exchange of the two identical centres, the sum is symmetric and the difference is antisymmetric. Their squared norms are $2(1+S)$ and $2(1-S)$, respectively, so the normalized combinations are

$$
\psi_\pm=\frac{\phi_A\pm\phi_B}{\sqrt{2(1\pm S)}}.
$$

Define $H_{AA}=\langle\phi_A|\hat H_e|\phi_A\rangle$ and $H_{AB}=\langle\phi_A|\hat H_e|\phi_B\rangle$. The identical centres give $H_{AA}=H_{BB}$, and the real basis gives $H_{AB}=H_{BA}$. Taking the expectation value of $\hat H_e$ in each normalized combination yields

$$
\epsilon_\pm(R)=\frac{H_{AA}\pm H_{AB}}{1\pm S},
\qquad U_\pm(R)=\epsilon_\pm(R)+\frac{C}{R}.
$$

The density of each combination contains an interference term proportional to $\pm 2\phi_A\phi_B$. The symmetric combination increases the density between the protons. The antisymmetric combination has a node in the plane midway between them.

## Worked numerical example

Let $a_0$ be the Bohr radius, $\rho=R/a_0$ the dimensionless separation, and $E_h\approx27.2114\,\mathrm{eV}$ the hartree. At $R=2a_0$, the exact overlap for the two hydrogen $1s$ basis orbitals and the proton repulsion are

$$
S(\rho)=e^{-\rho}\left(1+\rho+\frac{\rho^2}{3}\right)
\approx 0.58645,\qquad \frac{C}{R}=\frac{E_h}{\rho}\approx13.61\,\mathrm{eV}.
$$

The normalization factors multiplying the sum and the difference are approximately $0.5614$ and $1.0996$. Calculating the potential curves additionally requires the electronic matrix elements.

## Practice and misconception checks

- Sketch both bond-axis wavefunctions and mark the midpoint. Predict which density vanishes there.
- Use the workbook to compare the orbital overlap and proton repulsion at two separations.
- Explain where the proton repulsion enters the energy calculation and why its contribution appears once.
- On a potential-energy sketch, label the separated-fragment threshold, $R_e$, $D_e$, and $D_0$.

## Reading and navigation

W. Demtröder, *Atoms, Molecules and Photons*, 2nd ed., §9.1 (the H₂⁺ molecular ion). Section 9.2 introduces neutral H₂. See also B. H. Bransden and C. J. Joachain, *Physics of Atoms and Molecules*, 2nd ed., Chapter 9 (molecular structure).

### Q1 journal reading

| Study | Connection to Lecture 17 |
| --- | --- |
| Shimajiri et al., *Nature* (2024), [10.1038/s41586-024-07965-1](https://doi.org/10.1038/s41586-024-07965-1) | Experimental evidence for a carbon–carbon one-electron σ bond. |
| Itatani et al., *Nature* (2004), [10.1038/nature03183](https://doi.org/10.1038/nature03183) | Tomographic reconstruction of a molecular orbital in N₂. |
| Sansone et al., *Nature* (2010), [10.1038/nature09084](https://doi.org/10.1038/nature09084) | Time-resolved electron localization following molecular photoionization. |
| Patra et al., *Science* (2020), [10.1126/science.aba0453](https://doi.org/10.1126/science.aba0453) | Determination of the proton–electron mass ratio from HD⁺ spectroscopy. |
| Alighanbari et al., *Nature* (2020), [10.1038/s41586-020-2261-5](https://doi.org/10.1038/s41586-020-2261-5) | Precision tests of quantum electrodynamics using HD⁺ ions. |
| Valahu et al., *Nature Chemistry* (2023), [10.1038/s41557-023-01300-3](https://doi.org/10.1038/s41557-023-01300-3) | Geometric-phase interference around a conical intersection, where coupled electronic surfaces matter. |

[Previous lecture](16-exchange-pauli.md) · [Books and reading](../books-and-reading.md) · [Course home](../README.md)
