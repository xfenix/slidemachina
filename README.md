# slidemachina benchmark

17 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.5.1 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 150 ms | 187 ms | 259 ms | 315 ms |
| Key press to screen update | 31 ms | 21 ms | 30 ms | 33 ms |
| Dev server to first slide | 1.15 s | 0.62 s | 3.51 s | 3.52 s |
| Production build | 0.74 s | 0.44 s | 2.56 s | 1.30 s |
| Build output size | 0.7 MB | 1.8 MB | 1.7 MB | 1.9 MB |
| PDF export | 1.4 s | 23.4 s | 4.6 s | — |
