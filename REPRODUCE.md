# Noiseless BBOB with IPOP at 20,000 D

This study compares IPOP-CMA-ES against the same strategy with the scalar [JANUS.inject callback](https://github.com/hongyuanyu/pycma/blob/b26f8e2b0b2c7d0f7f4e86f533efa1e2cc12ce13/cma/janus.py#L292-L309) in [pycma #404](https://github.com/CMA-ES/pycma/pull/404). Both use the same pycma checkout. JANUS only sees the scalar objective and the evaluated genotypes. It fits a local quadratic and may submit one damped step every fourth generation. The original signed-residual path and its exploration samples are inactive.

The suite consists of functions 1–24 and dimensions 2, 3, 5, 10, 20 and 40. The 20 instances are 11–15, 31–35 and 71–80, matching the [1,000 D comparison](https://github.com/hongyuanyu/pycma/tree/4fea7906f8b90f548a5d42ad09406ce3849f7539). That report used a scalar prototype. These runs call the integrated callback directly. All cases were rerun from the beginning.

## Reproduce the experiment

Use an empty working directory, Python 3.12 and Git. The recorded machine ran Windows x64 and Python 3.12.16. Extract the data archive and change into the directory containing this file. Run the following commands inside a clean virtual environment.

```shell
python -m pip install -r requirements.txt
python run.py --workers 12
python collect.py
python targets.py
python report.py
```

The first command installs pycma from the exact commit used for both methods. Workers use one numerical thread each. Completed shards are reusable only with identical settings. Remove incomplete output from a failed shard before resuming it. A rerun writes into `study/` so the included reference data in `recorded/` stay separate. Numerical libraries and hardware can affect the trajectories.

To check the archived observers and regenerate COCO figures without repeating the optimization, run `python targets.py recorded` and `python report.py recorded`. The latter requires a fresh report directory and may look up the COCO archive index. Its output includes the interactive viewer at `recorded/report/profiles/pprldflex.html`. COCO 2.9.5 warns that this benchmark uses 20 instances rather than its default 15. The validation checks all 20 instance IDs, evaluation counts and final target indicators for every function, dimension and algorithm.

## Design and counting

- Each method has a total of 20,000 × dimension evaluations per case, including all restarts. Every evaluated point counts, including the last partial generation. Runs stop when the final COCO target is reached or the shared budget is spent.
- A new strategy starts at a uniformly drawn mean in [−4, 4] per coordinate, with initial step size 2. The search is unconstrained. The first population size is the integer part of 4 + 3 ln(D). After a native stop, IPOP doubles the population size and resets the strategy and JANUS history.
- For a given dimension D, function f, instance i and zero-based restart r, the seed for each method is 10,000,000 D + 100,000 f + 100 i + r. Each algorithm uses its own stop times. The initial populations are checked in pairs using the SHA-256 hashes of the sampled genotypes.
- The five evaluation caps are read from each trajectory. The 51 COCO target gaps range from 100 to 10⁻⁸ in steps of 0.2 on the log10 scale. The final target contributes one binary outcome per case. The all-targets column counts reached case–target pairs, up to 51 per case. Those 51 outcomes are dependent. These are observed counts. COCO's standard runtime profiles additionally simulate restarts.
- The report uses cocopp 2.9.5 and its BBOB 2009 reference, with seed 404 and the full bootstrap setting. Counts are reproducible independently of the bootstrap.
- Both methods share the same instances as the earlier experiments. This is a budget extension on known cases. It does not establish a general advantage over CMA-ES or evaluate the original residual interface.

## Files

- `recorded/observer/` contains all native COCO traces. The aggregation script concatenates the unmodified observer blocks per function and dimension in instance order.
- `recorded/runs.csv` contains one row per trajectory, including hash checks, evaluation counts, restarts and injection counts. Timings include observer overhead and vary with machine load.
- `recorded/summary.csv` reports observed counts and paired final outcomes by dimension and budget.
- `recorded/target-hits.csv` breaks results down by budget, dimension, function and target. Rows marked `all` are subtotals.
- To verify agreement with the earlier budget, obtain `ipop-audit.csv` from the [earlier archive](https://raw.githubusercontent.com/hongyuanyu/pycma/4fea7906f8b90f548a5d42ad09406ce3849f7539/JANUS-COCO-data.zip) and its [target counts](https://raw.githubusercontent.com/hongyuanyu/pycma/4fea7906f8b90f548a5d42ad09406ce3849f7539/target-hits.csv). Run `python audit.py recorded path/to/ipop-audit.csv path/to/target-hits.csv`. The audit compares first-run score hashes only for equal evaluation windows.
