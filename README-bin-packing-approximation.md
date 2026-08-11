# Efficient Bin Packing using Approximation Algorithm

An interactive, single-page visualizer for the **Bin Packing** problem, solved with the
**First Fit Decreasing (FFD)** approximation algorithm. Enter a set of item sizes and a bin
capacity, and watch items get sorted and packed live — with a direct comparison against
simpler heuristics and the theoretical lower bound.

## Why this problem

Packing items into the fewest fixed-capacity bins is NP-hard, so instead of searching for a
guaranteed-optimal packing, First Fit Decreasing sorts items largest-first and drops each one
into the first bin it fits, opening a new bin only when it must. It runs in O(n log n) and
provably never uses more than about 22% extra bins over optimal.

```
sort items descending by size
for each item:
  place in first bin with enough room
  else open a new bin

FFD(I) ≤ (11/9) · OPT(I) + 6/9
```

## Features

- **Flexible input** — enter item sizes and a bin capacity directly, or randomize a new item set.
- **Heuristic comparison strip** — shows the theoretical lower bound alongside Next Fit, First
  Fit, and First Fit Decreasing bin counts on the same input, so the approximation's real
  advantage is visible before you even run the animation.
- **Animated packing** — vertical bin containers fill live: an outline while a bin is being
  checked, a flash when an item doesn't fit and moves on, and each item settling into place with
  its size labeled. Play / pause / step / speed controls, plus a "currently placing" indicator.
- **Live trace log** — every fit check, skip, and new-bin decision.
- **Results** — final bin count, the lower bound for reference, average fill percentage, and a
  per-bin fill breakdown.
- Pure HTML/CSS/JavaScript, no build step, no dependencies.

## Tech stack

- HTML5, CSS3 (custom properties, flex layouts, animated transforms)
- Vanilla JavaScript (no frameworks/libraries)
- Google Fonts (Archivo, Space Mono, Inter)

## Getting started

No installation required.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

Then just open `index.html` in any modern browser — or double-click the file.

## How to use

1. Enter item sizes (comma-separated) and a bin capacity, or click **Randomize items**.
2. Click **Pack with FFD**.
3. Watch bins fill with **Play**, or step through the packing manually.
4. Scroll down for the final bin count, comparison against the lower bound, and per-bin fill
   percentages.

## Complexity

| | |
|---|---|
| Time              | O(n log n) |
| Approximation ratio | FFD(I) ≤ (11/9)·OPT(I) + 1 |

> Note: true optimal bin packing is NP-hard, so the app compares FFD against a provable lower
> bound (⌈ Σ size / capacity ⌉) rather than a guaranteed optimal count.

## Project structure

```
.
├── index.html      # everything — markup, styles, and logic in one file
└── README.md
```

## License

This project is open source and available under the [MIT License](LICENSE).
