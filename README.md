# A role-aware knowledge graph for tracing UAV flight-log replay

The graph connects each monitoring rule to its parameters and the flight observations used in replay. This repository contains the study inputs, implementation and results. See the [companion index](companions/README.md) for the data needed to reproduce each experiment.

## Current downloads

Download the [study software and inputs](software/frozen-study.zip), [24 companion archives](companions/README.md) and [follow-up results](supplementary/Follow_up_results.zip) from this revision. The 12 synthetic trajectories are in `data/monitor/original_12/` inside the study ZIP. The source review section below links to the earlier attribution record.

## Data by figure and table

| Paper result | Files |
| --- | --- |
| Graph used by the monitor | [Nodes](data/graph/nodes.csv), [relationships](data/graph/relationships.csv) and [parameter bindings](data/graph/bindings.csv) |
| Table 9, ambiguity of parameter assignments | [One row per formula](data/table-9-parameter-assignments.csv). Across 24 formulas, matching by kind and unit with ordered recovery thresholds gives 600 assignments in total. With explicit bindings, each formula has one. |
| Figure 9, speed recovery on the RflyMAD log | [N06 parameter sources](data/n06-parameter-sources.json) and [instructions for reconstructing the plotted points](companions/Figure9_audit_companion.zip) |
| Effect of changing the speed threshold | In the [follow-up results](supplementary/Follow_up_results.zip), open `research/graph_scale/counterfactual_replay.json` for the nine configurations before and after the change. |

The [companion index](companions/README.md) lists all 24 archives by experiment and identifies the ones that require an upstream flight log. The [follow-up results](supplementary/Follow_up_results.zip) also include quantity checks, language baselines, monitor comparisons and replay summaries.

## Source review

The author reports reading all 19 original Chinese texts and making an independent judgment on each without consulting the preliminary results during final review.

**Author clarification.** The author reports preparing the 19 preliminary assessments, the four reference formulas (C01–C04) and the three associated review and calculation files by hand. The archived records attribute preliminary work to AI. The author describes those labels as test entries.

The [study archive](software/frozen-study.zip) also documents the earlier review stages. See `research/ablation/source_review_19.csv` for the preliminary assessments and `data/annotation/source_fidelity_19_human_reviewed.csv` for the judgments of reviewers A and B and adjudicator C.

The author designed the 12 synthetic test trajectories, including the timestamps and speed values. The [archived study package](https://github.com/Viktor-Nie/uav-replay-reproduction/blob/5fbac17a810f850b6c1c64332231830843f36c37/software/frozen-study.zip) documents the attribution correction, preliminary checks and original checksums in `TRACE_DESIGN.txt`.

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
