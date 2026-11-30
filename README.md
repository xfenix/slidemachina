# slidemachina benchmark

30 November 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.2.1 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 149 ms | 178 ms | 261 ms | 273 ms |
| Key press to screen update | 26 ms | 16 ms | 28 ms | 27 ms |
| Dev server to first slide | 1.07 s | 0.61 s | 3.87 s | 3.29 s |
| Production build | 0.86 s | 0.39 s | 2.99 s | 1.18 s |
| Build output size | 0.7 MB | 1.8 MB | 0.9 MB | 1.9 MB |
| PDF export | 1.3 s | 23.2 s | 4.5 s | — |
