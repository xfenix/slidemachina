# slidemachina benchmark

29 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.6.0 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 130 ms | 131 ms | 261 ms | 251 ms |
| Key press to screen update | 23 ms | 16 ms | 20 ms | 25 ms |
| Dev server to first slide | 0.77 s | 0.47 s | 2.64 s | 2.73 s |
| Production build | 0.75 s | 0.31 s | 1.77 s | 0.86 s |
| Build output size | 0.7 MB | 1.8 MB | 1.8 MB | 1.8 MB |
| PDF export | 1.0 s | 22.9 s | 3.5 s | — |
