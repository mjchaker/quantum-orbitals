# Hydrogen Atom Orbitals

Interactive 3D clouds of hydrogen's quantum states, from single orbitals to electrons in motion. A zero-dependency, single-file WebGL app.

![deps](https://img.shields.io/badge/deps-none-brightgreen) ![WebGL](https://img.shields.io/badge/WebGL-2.0-blue)

## The clouds

- **Orbitals**: any |n, l, m> state for n = 1–10, as complex Lz eigenstates (colour = phase) or real chemistry-style orbitals (colour = sign)
- **In motion**: superpositions that evolve in real time, including an electron wave packet orbiting the nucleus, the Lyman-α dipole, breathing shells, a five-petal pinwheel, and an electron shuttling between two protons
- **Sculptures**: icosahedral and cubic harmonics, a Stark "comet", an sp³ hybrid
- **Molecules**: H₂⁺ bonding and antibonding, benzene ring current and π*

## How it works

- Radial part Rₙₗ(r) from generalized Laguerre polynomials, angular part Yₗₘ(θ, φ) from associated Legendre functions
- Points are drawn from the mixture Σ|cᵢ|²|ψᵢ|² by inverse-CDF sampling. Single-energy states add a rejection step, so points follow |ψ|² directly
- For several energies, each point carries its component amplitudes and the vertex shader weights it by |ψ(x,t)|² / mixture, so the density evolves without resampling
- *Probability current* moves points at the angular speed m/ρ² of an Lz eigenstate (capped very close to the axis), which leaves the density unchanged
- Rendering is additive into an HDR buffer with per-cloud auto-exposure, bloom, and tone mapping that keeps colour in dense regions

The molecules are LCAO approximations built from atomic orbitals. Everything else uses the analytic non-relativistic hydrogen solutions.

## Controls

Drag to rotate, scroll or pinch to zoom, ← → to change cloud, space to pause time, H to hide the interface. The panel has cutaway and slice views, four palettes, and point count, softness, brightness, glow and speed. The URL hash links to the current cloud.

## Run

Open `index.html` in any modern browser with WebGL 2. There is no build step and no server.
