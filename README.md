# Scalar JANUS and CMA-ES on noiseless BBOB

These are the COCO results for [pycma #404](https://github.com/CMA-ES/pycma/pull/404). The objective supplies a single scalar fitness value. The [JANUS callback](https://github.com/hongyuanyu/pycma/blob/b26f8e2b0b2c7d0f7f4e86f533efa1e2cc12ce13/cma/janus.py) uses recent points and their scores to propose at most one candidate every fourth generation.

- [Download the full COCO comparison](https://raw.githubusercontent.com/hongyuanyu/pycma/codex/janus-bbob-404/JANUS-COCO-report.zip) and open `index.html` after extraction. It includes the per-function results, scaling plots, ERT tables and scatter plots.
- [Download the raw observer files and reproduction scripts](https://raw.githubusercontent.com/hongyuanyu/pycma/codex/janus-bbob-404/JANUS-COCO-data.zip). The archive includes four COCO datasets, the two run logs and instructions for rebuilding the reports.
- [Download observed target counts](https://raw.githubusercontent.com/hongyuanyu/pycma/codex/janus-bbob-404/target-hits.csv) by function, dimension and precision. [SHA-256 checksums](SHA256SUMS) cover both archives.

## Experiment

Both methods used matched initial populations on functions 1–24, dimensions 2, 3, 5, 10, 20 and 40, and instances 11–15, 31–35 and 71–80. Each method had a budget of 1,000 × dimension per case, including any restarts. The IPOP runs doubled the population size at each restart and shared their first run with the single-run comparison.

Each plot covers 51 precisions from 10² to 10⁻⁸. COCO simulates restarts to estimate the runtime distributions. The CSV reports target hits observed within the actual evaluation budget. A case can reach up to 51 different precisions. Rows marked `all` are subtotals.

## Without restarts

![COCO runtime distributions without restarts across all six dimensions](ECDF-single.png)

## With IPOP restarts

![COCO runtime distributions with IPOP across all six dimensions](ECDF-ipop.png)

## Reproducibility

The runs used the scalar interpolation prototype included as `interpolated_residuals.py` in the report archive. The same proposal rule is now in `JANUS.inject`. As a cross-check, the integrated callback reproduced the complete first-run fitness sequences for functions 1, 8, 15 and 21 on instances 11, 31 and 71 in each of the six dimensions. The data archive documents which single-run logs were reconstructed from the recorded seeds and verified against their original fitness hashes.
