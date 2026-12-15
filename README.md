# slidemachina benchmark

15 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.3.1 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 133 ms | 156 ms | 270 ms | 297 ms |
| Key press to screen update | 37 ms | 16 ms | 23 ms | 28 ms |
| Dev server to first slide | 0.97 s | 0.59 s | 3.36 s | 3.31 s |
| Production build | 0.68 s | 0.37 s | 2.41 s | 1.12 s |
| Build output size | 0.7 MB | 1.8 MB | 1.7 MB | 1.9 MB |
| PDF export | 1.2 s | 23.2 s | 4.0 s | — |
