# Relationshapez: Fibonacci Shapes

This project is a single-file HTML activity for exploring three geometric appearances of the Fibonacci sequence. It is designed for small screens and can be run locally or hosted online.

Remote URL:

https://relationshapez.github.io/fibonacci_shapes/

## Files

- `index.html` — the complete interactive activity.
- `README.md` — this documentation file.

## How to use

Open `index.html` in a web browser. Choose one of the three tabs at the top of the screen:

1. **Spiral**
2. **Trapezoids**
3. **Curry**

Use the value of **N** to choose how many Fibonacci terms are represented. The `−` and `+` buttons decrease or increase the value without retyping it. Each graphic supports panning and zooming with a mouse, trackpad, or touch gestures. The Trapezoids tab defaults to `N = 2`. The Curry tab uses a default value of `N = 6` and allows values down to `N = 4`.

The interface is intentionally minimal. The mathematical explanations are included here rather than in the HTML page.

## Shape 1: Spiral Tiling

The Spiral tab displays the familiar Fibonacci square tiling. The first two squares have side length 1, and each later square has side length equal to the sum of the previous two side lengths:

```text
1, 1, 2, 3, 5, 8, 13, ...
```

The squares are attached in a rotating pattern so that the total rectangle grows by one Fibonacci square at a time. Quarter-circle arcs are drawn inside the squares to suggest the well-known Fibonacci spiral.

This picture illustrates the recurrence relation

```text
F_n = F_{n-1} + F_{n-2}
```

geometrically: each new side length is built from the two previous side lengths.

## Shape 2: Trapezoids & Rhombii

The Trapezoids tab uses an equilateral triangular lattice. The large triangle points upward; it is the original triangular grid flipped vertically, with its top tip as the first tile. For a chosen value of `N`, the full lattice is an equilateral triangle with side length

```text
F_{N+1}
```

The lattice is not filled at first. Students click small triangular grid regions to reveal pieces. If the clicked region belongs to one of the hidden Fibonacci tiles, that small triangle is colored. The fill is semi-transparent so the triangular grid remains visible.

The hidden pieces are trapezoids. The `n`th trapezoid has:

```text
top length  = F_{n-2}
side length = F_{n-1}
base length = F_n
```

When the index is `0` or negative, the corresponding length is treated as `0`. Because of this, the first two trapezoids have top length `0`, so they appear as triangles.

The pieces are placed recursively inside the large triangular grid. Each new tile has all vertices on vertices of the original triangular grid, and every tile edge lies along one of the triangular grid lines. Each new tile touches the previous tile at a vertex but does not share an edge with any earlier tile. The second tile is the matching triangle whose top vertex is the right base vertex of the first tile. After that, the tiles alternate sides: even-numbered tiles begin at the right endpoint of the previous base, while odd-numbered tiles place their top-right endpoint at the left endpoint of the previous base. This makes the tiles zig-zag down the triangular lattice and leaves a rhombus-shaped gap on each super-row.

When all small triangular grid regions belonging to a trapezoid have been clicked, the tile is outlined, its bottom edge is briefly highlighted, and the corresponding Fibonacci number is displayed inside the tile. The label shows only the Fibonacci number, sized to fit inside the tile.

The **Reset** button clears the revealed regions for this tab and returns the Trapezoids value to `N = 2`.

The implementation stores tile vertices as triangular-grid coordinates first, then converts them to screen coordinates. The placement rule is deterministic, using the Fibonacci dimensions above and alternating the shared vertex from one side of the previous base to the other. This keeps tile vertices aligned with lattice vertices, keeps all tile edges on lattice lines, and prevents tile edges from overlapping earlier tile edges.

## Shape 3: Curry Paradox

The Curry tab shows two arrangements of the same four tiles drawn on a square grid. The tiles are semi-transparent so the grid remains visible.

For `N = 6`, the relevant Fibonacci numbers are

```text
F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13
```

The two arrangements are:

### Shape 1: 8 × 8 square

This arrangement covers an `8 × 8` square. Its four tiles are:

- Trapezoid: `(0,0), (5,0), (3,5), (0,5)`
- Trapezoid: `(5,0), (8,0), (8,5), (3,5)`
- Triangle: `(0,5), (8,5), (8,8)`
- Triangle: `(0,5), (8,8), (0,8)`

In general, replace `8` with `F_N`, `5` with `F_{N-1}`, and `3` with `F_{N-2}`.

So the generalized coordinates are:

- Trapezoid: `(0,0), (F_{N-1},0), (F_{N-2},F_{N-1}), (0,F_{N-1})`
- Trapezoid: `(F_{N-1},0), (F_N,0), (F_N,F_{N-1}), (F_{N-2},F_{N-1})`
- Triangle: `(0,F_{N-1}), (F_N,F_{N-1}), (F_N,F_N)`
- Triangle: `(0,F_{N-1}), (F_N,F_N), (0,F_N)`

### Shape 2: 13 × 5 rectangle

This arrangement covers a `13 × 5` rectangle. Its four tiles are:

- Trapezoid: `(0,0), (5,2), (5,5), (0,5)`
- Trapezoid: `(8,0), (13,0), (13,5), (8,3)`
- Triangle: `(0,0), (8,0), (8,3)`
- Triangle: `(5,2), (5,5), (13,5)`

Here `2 = 5 - 3`. In general, replace `13` with `F_{N+1}`, `8` with `F_N`, `5` with `F_{N-1}`, and `3` with `F_{N-2}`.

So the generalized coordinates are:

- Trapezoid: `(0,0), (F_{N-1},F_{N-1}-F_{N-2}), (F_{N-1},F_{N-1}), (0,F_{N-1})`
- Trapezoid: `(F_N,0), (F_{N+1},0), (F_{N+1},F_{N-1}), (F_N,F_{N-2})`
- Triangle: `(0,0), (F_N,0), (F_N,F_{N-2})`
- Triangle: `(F_{N-1},F_{N-1}-F_{N-2}), (F_{N-1},F_{N-1}), (F_{N+1},F_{N-1})`

These are the coordinates students can copy onto graph paper if they want to cut out the four pieces and test the dissection by hand.

The apparent paradox is that the same four tiles can be arranged into two outer shapes whose areas look inconsistent. The effect comes from the geometry of the pieces and the near-alignment of edges coming from consecutive Fibonacci numbers.

This is related to Cassini's property of Fibonacci numbers.

## Design notes

The activity uses the George Washington University buff and blue color scheme:

- GW Blue: `#033C5A`
- GW Buff: `#D6BF91`

The HTML is self-contained and does not require external JavaScript libraries.

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
