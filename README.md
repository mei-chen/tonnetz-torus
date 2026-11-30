# Tonnetz Torus

An interactive, neon Tonnetz (tone network) wrapped around a torus. One HTML file, no build step.

**Live:** https://mei-chen.github.io/tonnetz-torus/

## The lattice

- Around the ring: perfect fifths (+7)
- Around the tube: minor thirds (+3)
- Diagonals: major thirds (+4)
- Every triangle is a triad: blue = major, pink = minor. All 12 pitch classes and 24 triads appear.

## Why triangles, why a donut

A piano orders notes by pitch; this map puts notes next to each other when they sound good together. Up a major third (+4) then a minor third (+3) lands a perfect fifth (+7) above where you started, because 4 + 3 = 7. So C, E and G are all neighbours of each other, which makes a triangle: the C major chord. Neighbouring triangles share two notes, so the P/L/R chord moves change only one note.

There are only 12 notes, so the grid repeats. Four minor thirds bring you back to the same note, so the grid's top and bottom edges match and it rolls into a tube. Twelve fifths bring you back too, so the tube's ends match and it closes into a donut. Tap **Why triangles? Why a donut?** in the app for the illustrated version.

The explainer also covers why these steps sound good: a fifth (3/2) and the two thirds (5/4, 6/5) are the simplest frequency ratios after the octave and the fourth, so their harmonics line up early. A major chord is 4 : 5 : 6, a slice of one note's harmonic series. It also covers why equal temperament is what lets the donut close.

The keyboard under the chord name shows the notes that are sounding. Chords are voice-led: on each P, L or R, two keys stay down and one slides by one or two semitones.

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
| Tap a piano key | Play that note and light up its copies on the torus |
| `?` | Open the explainer |

## Run locally

Open `index.html` in a browser, or `python3 -m http.server`.
