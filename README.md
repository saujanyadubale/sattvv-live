# SAT-V&V

A software-only testbed for studying how a spacecraft verification campaign should choose its next test. A synthetic small-satellite model (EPS, thermal and single-axis ADCS) is run with injected faults, and different scheduling strategies decide which of 20 verification procedures to execute within a time budget. The project compares those strategies on detection, false failures and diagnostic usefulness.

Everything here is synthetic. There is no flight hardware, flight CAD or calibrated telemetry, and none of the results are flight validation.

## What's included

- **Spacecraft model** (`satvv/dynamics.py`, `coupled.py`, `adcs.py`): time-stepped power, thermal and attitude dynamics with finite, recurring and ramping fault episodes.
- **Verification catalog** (`verification.py`, `integrated.py`): requirement-level test procedures. Only an executed test can produce a FAIL; monitoring alerts are kept separate.
- **Scheduling strategies**: fixed order, temporal adaptive, Bayesian information gain (`active_diagnosis.py`), an offline-trained random-forest test ranker (`learned_ranking.py`), and a predictive-active policy with coverage safeguards (`coverage.py`) and short-horizon risk-aware planning (`planner.py`).
- **Monitoring and forecasting**: CUSUM and classical/ML detectors (`monitoring.py`, `ml_benchmark.py`), causal voltage/thermal forecasts with split-conformal bands (`forecast.py`), and a weak-signal observer (`weak_monitor.py`).
- **Evidence and diagnosis**: reproducible evidence-quality checks (`evidence.py`) and illustrative Bayesian fault signatures (`diagnosis.py`).
- **Random challenges** (`challenge.py`): seeded hidden-fault scenarios whose ground truth is only revealed after a run.
- **Browser app** (`web/`): run experiments, compare strategies, replay a mission in 3D, and read how each model works.

## Getting started

```bash
conda env create -f environment.yml     # or: pip install -r requirements.txt
conda activate satvv
python -m unittest discover -s tests
python -m satvv serve                   # http://127.0.0.1:8765
```

Useful pages once the server is running:

| Path | What it shows |
|---|---|
| `/` | Main app: configure or randomize a fault, run one strategy or compare all five, replay the mission |
| `/classic` | Earlier single-page lab interface |
| `/how-it-works` | Architecture diagram and model descriptions |
| `/industry` | Comparison with documented capabilities of existing tools |
| `/reference` | Test procedure reference |

## Command line

`python -m satvv --help` lists every command. The main ones:

```bash
python -m satvv pipeline --scenario resistance_ramp --policy predictive_active --budget 30
python -m satvv bench-challenge        # paired benchmark on random challenges
python -m satvv bench-pipeline         # paired compound-fault benchmark
python -m satvv forecast --scenario heater_fault --signal temperature_c --horizon 300
python -m satvv adcs-suite
```

Benchmarks write to `results/<topic>/`. The committed results are the ones quoted in the docs.

## Deployment

`satvv/deployment_server.py` wraps the app with request-size limits, bounded parameters and rate limiting. The `Dockerfile` and `render.yaml` deploy it as a single web service on port 10000.

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `10000` | Listening port |
| `SATVV_MAX_COMPUTE` | `3` | Concurrent simulation requests |
| `SATVV_POSTS_PER_MINUTE` | `60` | Global POST rate limit |

Don't expose `python -m satvv serve` to the internet; it is a local development server.

## Layout

```
satvv/     simulator, strategies, benchmarks, HTTP servers
web/       browser frontend
tests/     unit, regression and API tests
docs/      protocols, model notes and traceability tables
results/   archived benchmark outputs
```

## Limitations

- Fault likelihoods and diagnostic signatures are expert priors for this model, not calibrated probabilities.
- ML components are trained on synthetic campaigns only.
- A red subsystem in the viewer means a failed requirement check on that subsystem, not a localized root cause.
- The optional 3D view can load NASA's public ICECube CubeSat model ([NASA 3D Resources](https://science.nasa.gov/3d-resources/cubesat-icecube/)) as visual reference only. It is not bundled, and its use implies no NASA involvement or endorsement.
