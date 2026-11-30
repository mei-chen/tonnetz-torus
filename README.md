# Tonnetz Torus

An interactive, neon Tonnetz (tone network) wrapped around a torus. One HTML file, no build step.

**Live:** https://mei-chen.github.io/tonnetz-torus/

## The lattice

- Around the ring: perfect fifths (+7)
- Around the tube: minor thirds (+3)
- Diagonals: major thirds (+4)
- Every triangle is a triad: blue = major, pink = minor. All 12 pitch classes and 24 triads appear.

## Controls

| Input | Does |
| --- | --- |
| Drag / scroll | Orbit / zoom |
| Tap a node | Play that pitch, light up its six triads |
| Tap a triangle | Play and select that triad |
| `P` `L` `R` | Neo-Riemannian Parallel, Leading-tone, Relative moves |
| `Space` | Random P/L/R walk |
| `U` | Unroll the torus into the flat Tonnetz |
| `M` | Sound on/off |

## Run locally

Open `index.html` in a browser, or `python3 -m http.server`.
