# slidemachina benchmark

28 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.5.2 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 120 ms | 156 ms | 280 ms | 263 ms |
| Key press to screen update | 25 ms | 18 ms | 27 ms | 41 ms |
| Dev server to first slide | 0.89 s | 0.47 s | 2.74 s | 2.80 s |
| Production build | 0.57 s | 0.36 s | 1.90 s | 1.02 s |
| Build output size | 0.7 MB | 1.8 MB | 1.8 MB | 1.8 MB |
| PDF export | 1.1 s | 23.0 s | 3.7 s | — |
