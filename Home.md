Detailed usage documentation for [`rupturesRcpp`](https://github.com/edelweiss611428/rupturesRcpp). For installation and a quick start, see the [README](https://github.com/edelweiss611428/rupturesRcpp#readme). These pages describe the development version on `main`; each class is also documented in R, e.g. `?PELT`.

- [Cost functions](Cost-functions): the options of each cost function, and user-defined (`"Custom"`) costs, including the risk of data mismatch.
- [Segmentation classes](Segmentation-classes): `binSeg`, `Window`, `PELT` and `Dynp`, their methods and active bindings.
- [Model selection](Model-selection): `$getHistory()`, `$plotElbow()`, `$predict(nBkps = ...)`, and exact segmentation for a given number of change-points with `Dynp`.
- [Segment costs and parameters](Segment-costs-and-parameters): `$segments()` and `costFactory`.
- [Worked examples](Worked-examples): the simulated SIGMA and VAR examples with `binSeg`.
