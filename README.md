# slidemachina benchmark

7 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.2.1 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 160 ms | 204 ms | 270 ms | 426 ms |
| Key press to screen update | 38 ms | 19 ms | 29 ms | 35 ms |
| Dev server to first slide | 1.25 s | 0.66 s | 4.73 s | 4.07 s |
| Production build | 0.85 s | 0.47 s | 3.38 s | 1.48 s |
| Build output size | 0.7 MB | 1.8 MB | 0.9 MB | 1.9 MB |
| PDF export | 1.6 s | 23.6 s | 5.4 s | — |
