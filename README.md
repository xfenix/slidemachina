# slidemachina benchmark

21 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.5.2 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 119 ms | 158 ms | 263 ms | 260 ms |
| Key press to screen update | 27 ms | 15 ms | 19 ms | 24 ms |
| Dev server to first slide | 0.88 s | 0.47 s | 2.67 s | 2.70 s |
| Production build | 0.61 s | 0.35 s | 1.80 s | 0.94 s |
| Build output size | 0.7 MB | 1.8 MB | 1.8 MB | 1.9 MB |
| PDF export | 1.1 s | 22.9 s | 3.5 s | — |
