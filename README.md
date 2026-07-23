# Hydrogen Atom Orbitals

Interactive 3D visualization of the quantum orbitals of the hydrogen atom — a zero-dependency, single-file WebGL app.

![screenshot](https://img.shields.io/badge/deps-none-brightgreen) ![](https://img.shields.io/badge/WebGL-1.0-blue)

## What it does

Renders Monte-Carlo point clouds of the exact probability density **|ψₙₗₘ|²** from the analytic solutions of the Schrödinger equation for hydrogen:

- **Radial part** Rₙₗ(r) via generalized Laguerre polynomials (stable three-term recurrence, log-factorial normalization)
- **Angular part** Yₗₘ(θ, φ) via associated Legendre functions with Condon–Shortley phase
- Points are sampled from the *true* density using inverse-CDF sampling in r (density r²R²) and θ (density |Θ|² sin θ), with a rejection step in φ for real orbitals — no approximations, no MCMC autocorrelation

## Features

- Quantum numbers n = 1–7 with valid ℓ / m ranges enforced, plus presets (1s, 2p, 3d, 3dz², 4f, 4dxy, 5f, 6h)
- **Complex ψ** mode — Lz eigenstates, hue encodes the phase e^(imφ)
- **Real orbital** mode — chemistry-style combinations (pₓ, d_xy, …), color encodes the sign of ψ
- Drag to rotate, scroll to zoom, auto-rotate, cross-section cut, point count / size / brightness controls
- Info panel: energy Eₙ = −13.6/n² eV, radial & angular node counts, ⟨r⟩ in Bohr radii, level degeneracy

## Run

Open `index.html` in any modern browser. That's it — no build step, no dependencies, no server required.
