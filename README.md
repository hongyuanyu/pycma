# IPOP-CMA-ES with and without the scalar JANUS callback

Noiseless BBOB · 24 functions · 6 dimensions · 20 instances · 20,000 evaluations per dimension, including restarts.

[Interactive COCO report (ZIP)](https://raw.githubusercontent.com/hongyuanyu/pycma/codex/janus-bbob-404-ipop20k/JANUS-IPOP-20kD-report.zip) · [Observer data and scripts (ZIP)](https://raw.githubusercontent.com/hongyuanyu/pycma/codex/janus-bbob-404-ipop20k/JANUS-IPOP-20kD-data.zip) · [Methods](REPRODUCE.md) · [Full counts](target-hits.csv) · [Checksums](SHA256SUMS)

Open `index.html` after extracting the report, then choose **Dynamic navigation** to move between functions and dimensions with the arrow keys.

Both algorithms use the same pycma revision and paired initial populations. **JANUS** denotes IPOP-CMA-ES with the [scalar callback](https://github.com/hongyuanyu/pycma/blob/b26f8e2b0b2c7d0f7f4e86f533efa1e2cc12ce13/cma/janus.py#L292-L309). BBOB supplies scalar objectives. The original signed-residual interface is outside this comparison.

## Runtime profiles

Select any chart to enlarge it. The light reference curve is the best BBOB 2009 performance.

| 2D | 3D | 5D |
|:--:|:--:|:--:|
| [![2D](plots/pprldmany_02D_noiselessall.svg)](plots/pprldmany_02D_noiselessall.svg) | [![3D](plots/pprldmany_03D_noiselessall.svg)](plots/pprldmany_03D_noiselessall.svg) | [![5D](plots/pprldmany_05D_noiselessall.svg)](plots/pprldmany_05D_noiselessall.svg) |

| 10D | 20D | 40D |
|:--:|:--:|:--:|
| [![10D](plots/pprldmany_10D_noiselessall.svg)](plots/pprldmany_10D_noiselessall.svg) | [![20D](plots/pprldmany_20D_noiselessall.svg)](plots/pprldmany_20D_noiselessall.svg) | [![40D](plots/pprldmany_40D_noiselessall.svg)](plots/pprldmany_40D_noiselessall.svg) |

## Observed hits

Each method has 2,880 cases and 146,880 case–target pairs across 51 gaps from 10² to 10⁻⁸. A case can contribute up to 51 hits and one final hit. Each row uses the recorded trajectories truncated at that budget. COCO uses simulated restarts for the profiles above.

| Budget | CMA-ES · all | JANUS · all | CMA-ES · 10⁻⁸ | JANUS · 10⁻⁸ |
|---:|---:|---:|---:|---:|
| 1,000 D | 92,934 | 96,238 | 1,457 | 1,518 |
| 2,000 D | 104,149 | 105,675 | 1,762 | 1,799 |
| 5,000 D | 113,595 | 114,550 | 2,013 | 2,052 |
| 10,000 D | 118,194 | 118,263 | 2,166 | 2,174 |
| 20,000 D | 121,575 | 121,541 | 2,249 | 2,251 |

At 20,000 D, both methods reached the final target in 2,208 cases. CMA-ES alone reached it in 41, JANUS alone in 43. [Paired outcomes by dimension](summary.csv).

## Browse by function

Select a dimension for a runtime profile, or compare scaling and evaluation counts for each function.

| Function or group | 2D | 3D | 5D | 10D | 20D | 40D | Scaling | Scatter |
|:--|--:|--:|--:|--:|--:|--:|:--:|:--:|
| 1 - Sphere | [2D](plots/pprldmany_f001_02D.svg) | [3D](plots/pprldmany_f001_03D.svg) | [5D](plots/pprldmany_f001_05D.svg) | [10D](plots/pprldmany_f001_10D.svg) | [20D](plots/pprldmany_f001_20D.svg) | [40D](plots/pprldmany_f001_40D.svg) | [ERT](plots/ppfigs_f001.svg) | [Plot](plots/ppscatter_f001.svg) |
| 2 - Ellipsoid separable | [2D](plots/pprldmany_f002_02D.svg) | [3D](plots/pprldmany_f002_03D.svg) | [5D](plots/pprldmany_f002_05D.svg) | [10D](plots/pprldmany_f002_10D.svg) | [20D](plots/pprldmany_f002_20D.svg) | [40D](plots/pprldmany_f002_40D.svg) | [ERT](plots/ppfigs_f002.svg) | [Plot](plots/ppscatter_f002.svg) |
| 3 - Rastrigin separable | [2D](plots/pprldmany_f003_02D.svg) | [3D](plots/pprldmany_f003_03D.svg) | [5D](plots/pprldmany_f003_05D.svg) | [10D](plots/pprldmany_f003_10D.svg) | [20D](plots/pprldmany_f003_20D.svg) | [40D](plots/pprldmany_f003_40D.svg) | [ERT](plots/ppfigs_f003.svg) | [Plot](plots/ppscatter_f003.svg) |
| 4 - Skew Rastrigin-Bueche | [2D](plots/pprldmany_f004_02D.svg) | [3D](plots/pprldmany_f004_03D.svg) | [5D](plots/pprldmany_f004_05D.svg) | [10D](plots/pprldmany_f004_10D.svg) | [20D](plots/pprldmany_f004_20D.svg) | [40D](plots/pprldmany_f004_40D.svg) | [ERT](plots/ppfigs_f004.svg) | [Plot](plots/ppscatter_f004.svg) |
| 5 - Linear slope | [2D](plots/pprldmany_f005_02D.svg) | [3D](plots/pprldmany_f005_03D.svg) | [5D](plots/pprldmany_f005_05D.svg) | [10D](plots/pprldmany_f005_10D.svg) | [20D](plots/pprldmany_f005_20D.svg) | [40D](plots/pprldmany_f005_40D.svg) | [ERT](plots/ppfigs_f005.svg) | [Plot](plots/ppscatter_f005.svg) |
| 6 - Attractive sector | [2D](plots/pprldmany_f006_02D.svg) | [3D](plots/pprldmany_f006_03D.svg) | [5D](plots/pprldmany_f006_05D.svg) | [10D](plots/pprldmany_f006_10D.svg) | [20D](plots/pprldmany_f006_20D.svg) | [40D](plots/pprldmany_f006_40D.svg) | [ERT](plots/ppfigs_f006.svg) | [Plot](plots/ppscatter_f006.svg) |
| 7 - Step-ellipsoid | [2D](plots/pprldmany_f007_02D.svg) | [3D](plots/pprldmany_f007_03D.svg) | [5D](plots/pprldmany_f007_05D.svg) | [10D](plots/pprldmany_f007_10D.svg) | [20D](plots/pprldmany_f007_20D.svg) | [40D](plots/pprldmany_f007_40D.svg) | [ERT](plots/ppfigs_f007.svg) | [Plot](plots/ppscatter_f007.svg) |
| 8 - Rosenbrock original | [2D](plots/pprldmany_f008_02D.svg) | [3D](plots/pprldmany_f008_03D.svg) | [5D](plots/pprldmany_f008_05D.svg) | [10D](plots/pprldmany_f008_10D.svg) | [20D](plots/pprldmany_f008_20D.svg) | [40D](plots/pprldmany_f008_40D.svg) | [ERT](plots/ppfigs_f008.svg) | [Plot](plots/ppscatter_f008.svg) |
| 9 - Rosenbrock rotated | [2D](plots/pprldmany_f009_02D.svg) | [3D](plots/pprldmany_f009_03D.svg) | [5D](plots/pprldmany_f009_05D.svg) | [10D](plots/pprldmany_f009_10D.svg) | [20D](plots/pprldmany_f009_20D.svg) | [40D](plots/pprldmany_f009_40D.svg) | [ERT](plots/ppfigs_f009.svg) | [Plot](plots/ppscatter_f009.svg) |
| 10 - Ellipsoid | [2D](plots/pprldmany_f010_02D.svg) | [3D](plots/pprldmany_f010_03D.svg) | [5D](plots/pprldmany_f010_05D.svg) | [10D](plots/pprldmany_f010_10D.svg) | [20D](plots/pprldmany_f010_20D.svg) | [40D](plots/pprldmany_f010_40D.svg) | [ERT](plots/ppfigs_f010.svg) | [Plot](plots/ppscatter_f010.svg) |
| 11 - Discus | [2D](plots/pprldmany_f011_02D.svg) | [3D](plots/pprldmany_f011_03D.svg) | [5D](plots/pprldmany_f011_05D.svg) | [10D](plots/pprldmany_f011_10D.svg) | [20D](plots/pprldmany_f011_20D.svg) | [40D](plots/pprldmany_f011_40D.svg) | [ERT](plots/ppfigs_f011.svg) | [Plot](plots/ppscatter_f011.svg) |
| 12 - Bent cigar | [2D](plots/pprldmany_f012_02D.svg) | [3D](plots/pprldmany_f012_03D.svg) | [5D](plots/pprldmany_f012_05D.svg) | [10D](plots/pprldmany_f012_10D.svg) | [20D](plots/pprldmany_f012_20D.svg) | [40D](plots/pprldmany_f012_40D.svg) | [ERT](plots/ppfigs_f012.svg) | [Plot](plots/ppscatter_f012.svg) |
| 13 - Sharp ridge | [2D](plots/pprldmany_f013_02D.svg) | [3D](plots/pprldmany_f013_03D.svg) | [5D](plots/pprldmany_f013_05D.svg) | [10D](plots/pprldmany_f013_10D.svg) | [20D](plots/pprldmany_f013_20D.svg) | [40D](plots/pprldmany_f013_40D.svg) | [ERT](plots/ppfigs_f013.svg) | [Plot](plots/ppscatter_f013.svg) |
| 14 - Sum of different powers | [2D](plots/pprldmany_f014_02D.svg) | [3D](plots/pprldmany_f014_03D.svg) | [5D](plots/pprldmany_f014_05D.svg) | [10D](plots/pprldmany_f014_10D.svg) | [20D](plots/pprldmany_f014_20D.svg) | [40D](plots/pprldmany_f014_40D.svg) | [ERT](plots/ppfigs_f014.svg) | [Plot](plots/ppscatter_f014.svg) |
| 15 - Rastrigin | [2D](plots/pprldmany_f015_02D.svg) | [3D](plots/pprldmany_f015_03D.svg) | [5D](plots/pprldmany_f015_05D.svg) | [10D](plots/pprldmany_f015_10D.svg) | [20D](plots/pprldmany_f015_20D.svg) | [40D](plots/pprldmany_f015_40D.svg) | [ERT](plots/ppfigs_f015.svg) | [Plot](plots/ppscatter_f015.svg) |
| 16 - Weierstrass | [2D](plots/pprldmany_f016_02D.svg) | [3D](plots/pprldmany_f016_03D.svg) | [5D](plots/pprldmany_f016_05D.svg) | [10D](plots/pprldmany_f016_10D.svg) | [20D](plots/pprldmany_f016_20D.svg) | [40D](plots/pprldmany_f016_40D.svg) | [ERT](plots/ppfigs_f016.svg) | [Plot](plots/ppscatter_f016.svg) |
| 17 - Schaffer F7, condition 10 | [2D](plots/pprldmany_f017_02D.svg) | [3D](plots/pprldmany_f017_03D.svg) | [5D](plots/pprldmany_f017_05D.svg) | [10D](plots/pprldmany_f017_10D.svg) | [20D](plots/pprldmany_f017_20D.svg) | [40D](plots/pprldmany_f017_40D.svg) | [ERT](plots/ppfigs_f017.svg) | [Plot](plots/ppscatter_f017.svg) |
| 18 - Schaffer F7, condition 1000 | [2D](plots/pprldmany_f018_02D.svg) | [3D](plots/pprldmany_f018_03D.svg) | [5D](plots/pprldmany_f018_05D.svg) | [10D](plots/pprldmany_f018_10D.svg) | [20D](plots/pprldmany_f018_20D.svg) | [40D](plots/pprldmany_f018_40D.svg) | [ERT](plots/ppfigs_f018.svg) | [Plot](plots/ppscatter_f018.svg) |
| 19 - Griewank-Rosenbrock F8F2 | [2D](plots/pprldmany_f019_02D.svg) | [3D](plots/pprldmany_f019_03D.svg) | [5D](plots/pprldmany_f019_05D.svg) | [10D](plots/pprldmany_f019_10D.svg) | [20D](plots/pprldmany_f019_20D.svg) | [40D](plots/pprldmany_f019_40D.svg) | [ERT](plots/ppfigs_f019.svg) | [Plot](plots/ppscatter_f019.svg) |
| 20 - Schwefel x×sin(x) | [2D](plots/pprldmany_f020_02D.svg) | [3D](plots/pprldmany_f020_03D.svg) | [5D](plots/pprldmany_f020_05D.svg) | [10D](plots/pprldmany_f020_10D.svg) | [20D](plots/pprldmany_f020_20D.svg) | [40D](plots/pprldmany_f020_40D.svg) | [ERT](plots/ppfigs_f020.svg) | [Plot](plots/ppscatter_f020.svg) |
| 21 - Gallagher 101 peaks | [2D](plots/pprldmany_f021_02D.svg) | [3D](plots/pprldmany_f021_03D.svg) | [5D](plots/pprldmany_f021_05D.svg) | [10D](plots/pprldmany_f021_10D.svg) | [20D](plots/pprldmany_f021_20D.svg) | [40D](plots/pprldmany_f021_40D.svg) | [ERT](plots/ppfigs_f021.svg) | [Plot](plots/ppscatter_f021.svg) |
| 22 - Gallagher 21 peaks | [2D](plots/pprldmany_f022_02D.svg) | [3D](plots/pprldmany_f022_03D.svg) | [5D](plots/pprldmany_f022_05D.svg) | [10D](plots/pprldmany_f022_10D.svg) | [20D](plots/pprldmany_f022_20D.svg) | [40D](plots/pprldmany_f022_40D.svg) | [ERT](plots/ppfigs_f022.svg) | [Plot](plots/ppscatter_f022.svg) |
| 23 - Katsuura | [2D](plots/pprldmany_f023_02D.svg) | [3D](plots/pprldmany_f023_03D.svg) | [5D](plots/pprldmany_f023_05D.svg) | [10D](plots/pprldmany_f023_10D.svg) | [20D](plots/pprldmany_f023_20D.svg) | [40D](plots/pprldmany_f023_40D.svg) | [ERT](plots/ppfigs_f023.svg) | [Plot](plots/ppscatter_f023.svg) |
| 24 - Lunacek bi-Rastrigin | [2D](plots/pprldmany_f024_02D.svg) | [3D](plots/pprldmany_f024_03D.svg) | [5D](plots/pprldmany_f024_05D.svg) | [10D](plots/pprldmany_f024_10D.svg) | [20D](plots/pprldmany_f024_20D.svg) | [40D](plots/pprldmany_f024_40D.svg) | [ERT](plots/ppfigs_f024.svg) | [Plot](plots/ppscatter_f024.svg) |
| separable | [2D](plots/pprldmany_02D_separ.svg) | [3D](plots/pprldmany_03D_separ.svg) | [5D](plots/pprldmany_05D_separ.svg) | [10D](plots/pprldmany_10D_separ.svg) | [20D](plots/pprldmany_20D_separ.svg) | [40D](plots/pprldmany_40D_separ.svg) |  |  |
| low or moderate condition | [2D](plots/pprldmany_02D_lcond.svg) | [3D](plots/pprldmany_03D_lcond.svg) | [5D](plots/pprldmany_05D_lcond.svg) | [10D](plots/pprldmany_10D_lcond.svg) | [20D](plots/pprldmany_20D_lcond.svg) | [40D](plots/pprldmany_40D_lcond.svg) |  |  |
| high condition | [2D](plots/pprldmany_02D_hcond.svg) | [3D](plots/pprldmany_03D_hcond.svg) | [5D](plots/pprldmany_05D_hcond.svg) | [10D](plots/pprldmany_10D_hcond.svg) | [20D](plots/pprldmany_20D_hcond.svg) | [40D](plots/pprldmany_40D_hcond.svg) |  |  |
| multi-modal | [2D](plots/pprldmany_02D_multi.svg) | [3D](plots/pprldmany_03D_multi.svg) | [5D](plots/pprldmany_05D_multi.svg) | [10D](plots/pprldmany_10D_multi.svg) | [20D](plots/pprldmany_20D_multi.svg) | [40D](plots/pprldmany_40D_multi.svg) |  |  |
| multi-modal with weak global structure | [2D](plots/pprldmany_02D_mult2.svg) | [3D](plots/pprldmany_03D_mult2.svg) | [5D](plots/pprldmany_05D_mult2.svg) | [10D](plots/pprldmany_10D_mult2.svg) | [20D](plots/pprldmany_20D_mult2.svg) | [40D](plots/pprldmany_40D_mult2.svg) |  |  |
| all | [2D](plots/pprldmany_02D_noiselessall.svg) | [3D](plots/pprldmany_03D_noiselessall.svg) | [5D](plots/pprldmany_05D_noiselessall.svg) | [10D](plots/pprldmany_10D_noiselessall.svg) | [20D](plots/pprldmany_20D_noiselessall.svg) | [40D](plots/pprldmany_40D_noiselessall.svg) |  |  |

Figures and the offline viewer were generated with cocopp 2.9.5. [COCO license](LICENSE-cocopp.txt).
