# Source-led landscape and research comparison

This release **does not run external tools**, benchmark their performance, or inspect proprietary implementations. The website graph describes publicly documented **focus and role**, not an exhaustive feature checklist or ranking.

## Original sources

| Entry | Official or published source | Narrow interpretation used in website |
|---|---|---|
| OpenC3 COSMOS | [Official Requirements and Design](https://docs.openc3.com/docs/meta/requirements) | Software for command/telemetry server, telemetry limits, TestRunner/scripts, visualization and logging |
| NASA NOS3 | [Official NASA NOS3 documentation](https://github.com/nasa/nos3/wiki) | Software-only spacecraft testbed, simulated interfaces, mission software and ground software integration |
| NASA ADAPT | [NASA ADAPT data portal](https://data.nasa.gov/dataset/adapt-dataset) | Electrical power testbed with physical/software fault injection and recorded telemetry |
| NASA HyDE | [NASA technical report 20120007370](https://ntrs.nasa.gov/citations/20120007370) | Hybrid stochastic model-based diagnosis from discrete and continuous behavior |
| ESA OPS-SAT-AD | [Scientific Data article (2025)](https://www.nature.com/articles/s41597-025-05035-3) | 2,123 labeled real spacecraft telemetry fragments across nine channels, with 30 anomaly detection algorithm baselines |
| ECSS verification | [ECSS-E-ST-10-02C Rev.1 (2018)](https://ecss.nl/standard/ecss-e-st-10-02c-rev-1-verification-1-february-2018/) | Verification strategy, program implementation and expected documentation |
| SAT-V&V prototype | `satvv/`, `docs/diagnostic-evidence-validation.md` | Simplified coupled simulator, 20 requirement test procedures, telemetry monitoring, forecasting, hypothesis updating, scheduling and evidence consistency checks |

## Reading the capability matrix

- **Documented focus** (●): central stated purpose in the cited source.
- **Related capability/scope** (◐): described as adjacent or enabled, but not the emphasized reason this source is included.
- **Not assessed** (·): the official page above was not used to verify that capability; **never interpret as absence**.
- **Prototype implementation** (◆): included in our Python code; **not independently validated against physical flight hardware**.

Both axes are analyst-selected conceptual dimensions, not externally agreed standard ratings. No claims that NOS3, COSMOS, ADAPT or HyDE cannot do active test scheduling should be inferred from this table. No claim of novelty is established by it.

## What our contribution is and isn't

Research objective: examine whether predictive and diagnostic information changes *which verification procedure should be run next* under a limited budget, compared with fixed, temporal and learned baselines.

The integration itself is not an established new algorithm. Demonstrating research merit requires independent models, unseen faults, calibrated forecasts and uncertainty, external datasets for passive detection, and ideally hardware-based experiments for active testing. **Real OPS-SAT-AD recordings cannot answer counterfactual questions about tests that were never executed.**

### Existing internal pilot benchmark (not updated in v0.9.5)

See `results/diagnostic-audit/RESULTS.md`. Internal verification strategies can be fairly compared under specified paired synthetic scenarios, although results remain sensitive to scenario design and are not transferable to real satellites without validation. Do **not** place the resulting fault-detection percentages next to externally published NOS3/OPS-SAT data as though they were head-to-head metrics.
