# A role-aware knowledge graph for tracing UAV flight-log replay

This is a working copy of the [published study materials](https://github.com/Viktor-Nie/uav-replay-graph/tree/b8c89be10f57b0c661571cdd6f11950a0b3bd40d). It includes the data, code and 24 companion archives for reproducing the paper. The external replay audit needs one additional [source bundle](companions/README.md#trace-a-replay-event-to-the-log).

## Data by figure and table

| Paper result | Files |
| --- | --- |
| Graph used by the monitor | [Nodes](data/graph/nodes.csv), [relationships](data/graph/relationships.csv) and [parameter bindings](data/graph/bindings.csv) |
| Table 9, ambiguity of parameter assignments | [One row per formula](data/table-9-parameter-assignments.csv). Across 24 formulas, matching by kind and unit with ordered recovery thresholds gives 600 assignments in total. With explicit bindings, each formula has one. |
| Figure 9, speed recovery on the RflyMAD log | [N06 parameter sources](data/n06-parameter-sources.json) and [instructions for reconstructing the plotted points](companions/Figure9_audit_companion.zip) |
| Effect of changing the speed threshold | In the [follow-up results](supplementary/Follow_up_results.zip), open `research/graph_scale/counterfactual_replay.json` for the nine configurations before and after the change. |

The [companion index](companions/README.md) lists all 24 archives by experiment and identifies the ones that require an upstream flight log. The [follow-up results](supplementary/Follow_up_results.zip) also include quantity checks, language baselines, monitor comparisons and replay summaries.

## Reproduction

Use Python 3.11 or later. From the root of a fresh clone, extract the [study software and inputs](software/frozen-study.zip), install the pinned dependencies, and run the core checks:

```sh
python -m zipfile -e software/frozen-study.zip work/study
python -m pip install -r work/study/requirements.txt
python work/study/reproduce.py --core-only --output results/core
```

Open `results/core/receipt.json` to check the results for 354 graph variants and 215 English strings. To include the monitor tests, annotation checks and verified IDF replay, run:

```sh
python work/study/reproduce.py --output results/full
```

Choose a new output directory for each run. Both commands use the supplied data and saved model outputs. For the optional raw-log runs, read `research/real_replay/SOURCE_INPUTS.md` inside the study archive. Browse the [graph checks and runtime monitor](src/uav_stkg) here. The study archive includes the regression suites and their fixtures.

The three bundled IDF_DS telemetry files come from Cesar Garcia Gascon and contributors and retain their CC BY 4.0 terms. Full attribution and the source-file manifest are included with the data in the study archive. [IDF_DS dataset](https://doi.org/10.5281/zenodo.16992976) · [License](https://creativecommons.org/licenses/by/4.0/)
