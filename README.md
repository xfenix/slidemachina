# slidemachina benchmark

11 December 2026. The same talk of 21 slides in the slidemachina of this commit and the latest reveal.js, Slidev and open-slide from npm, median of 5 runs.
The method is in [benchmark/](https://github.com/xfenix/slidemachina/tree/main/benchmark) of the main branch.

![The benchmark](benchmark.svg)

| | slidemachina 1.5.0 | reveal.js 6.0.2 | Slidev 53.2.1 | open-slide 2.6.0 |
|---|---|---|---|---|
| First slide on screen | 121 ms | 163 ms | 276 ms | 277 ms |
| Key press to screen update | 27 ms | 16 ms | 21 ms | 28 ms |
| Dev server to first slide | 0.93 s | 0.60 s | 3.27 s | 3.30 s |
| Production build | 0.66 s | 0.36 s | 2.39 s | 1.11 s |
| Build output size | 0.7 MB | 1.8 MB | 0.9 MB | 1.9 MB |
| PDF export | 1.3 s | 23.1 s | 4.2 s | — |
