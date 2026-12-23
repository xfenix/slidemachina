# slidemachina benchmark

23 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.5.2 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 119 ms | 164 ms | 274 ms | 283 ms |
| Key press to screen update | 28 ms | 14 ms | 22 ms | 30 ms |
| Dev server to first slide | 0.83 s | 0.50 s | 2.76 s | 2.83 s |
| Production build | 0.57 s | 0.34 s | 1.95 s | 1.00 s |
| Build output size | 0.7 MB | 1.8 MB | 1.8 MB | 1.9 MB |
| PDF export | 1.1 s | 23.0 s | 3.6 s | — |
