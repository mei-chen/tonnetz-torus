# Tonnetz Torus

An interactive, neon Tonnetz (tone network) wrapped around a torus. One HTML file, no build step.

**Live:** https://mei-chen.github.io/tonnetz-torus/

## The lattice

- Around the ring: perfect fifths (+7)
- Around the tube: minor thirds (+3)
- Diagonals: major thirds (+4)
- Every triangle is a triad: blue = major, pink = minor. All 12 pitch classes and 24 triads appear.

## Why it sounds good

Notes sound smooth together when their frequencies form small whole-number ratios, so their waves keep falling back into step. The web's three lines are the simplest ratios after the octave: fifth 3:2, major third 5:4, minor third 6:5. Each triangle's notes are all neighbours, so every pair is consonant (a major triad is about 4:5:6). P, L and R flip a triangle across an edge: two notes stay, one slides by a half or whole step, which is why those chord changes feel smooth. Tap **Why does it sound good?** in the app for the illustrated version.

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
| `?` | Open the explainer |

## Run locally

Open `index.html` in a browser, or `python3 -m http.server`.
