| Matrix | Size (n+m) | Method | Iterations | LinearSystemSolvers (s) | SPMR (s) | SPMR-MATLAB (s) |
|--------|------------|--------|------------|-------------------------|----------|-----------------|
| Grcar | 2000+1000 | SPMR-SC | 71 | 2.91 | 0.0378 | 1.84 |
| Grcar | 1000+500 | SPMR-NS | 74 | 37.2 | 0.464 | 0.120 |
| Maxwell (homogeneous #3) | 1504+481 | SPMR-NS | 242 | 13.2 | 1.14 | 0.218 |
| Maxwell (homogeneous #3) | 1504+481 | SPQMR-NS | 264 | 14.7 | 1.24 | 0.236 |
| Maxwell (homogeneous #1) | 88+25 | P-SPMR-NS | 8 | | | 0.0112 |
| Maxwell (homogeneous #2) | 368+113 | P-SPMR-NS | 8 | | | 0.0321 |
| Maxwell (homogeneous #3) | 1504+481 | P-SPMR-NS | 8 | 0.626 | | 0.147 |
| Maxwell (homogeneous #4) | 6080+1985 | P-SPMR-NS | 7 | | | 0.697 |
| Maxwell (homogeneous #5) | 24448+8065 | P-SPMR-NS | 7 | | | 3.79 |
| Maxwell (homogeneous #6) | 98048+32513 | P-SPMR-NS | 7 | | | 23.7 |
| Maxwell (homogeneous #7) | 392704+130561 | P-SPMR-NS | 7 | | | 143 |

The times cited exclude factorization times for projectors and preconditioners.

These benchmark results were obtained on an Intel(R) Core(TM) i7-960 3.20GHz CPU with 12GB of 2133MHz DDR3 RAM, running Ubuntu 18.04.1 LTS.