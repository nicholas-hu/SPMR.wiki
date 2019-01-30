| Matrix | Size (n+m) | Method | Iterations | LinearSystemSolvers (s) | SPMR (s) | SPMR-MATLAB (s) |
|--------|------------|--------|------------|-------------------------|----------|-----------------|
| Grcar | 2000+1000 | SPMR-SC | 71 | 2.91 | 0.0378 | 0.473 |
| Grcar | 1000+500 | SPMR-NS | 73 | 37.2 | 0.464 | 0.146 |
| Maxwell (homogeneous #3) | 1504+481 | SPMR-NS | 242 | 13.2 | 1.14 | 0.261 |
| Maxwell (homogeneous #3) | 1504+481 | SPQMR-NS | 264 | 14.7 | 1.24 | 0.243 |

These benchmark results were obtained on an Intel(R) Core(TM) i7-960 3.20GHz CPU with 12GB of 2133MHz DDR3 RAM, running Ubuntu 18.04.1 LTS.