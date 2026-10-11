# Data preparation

TwoRoom, Reacher, Push-T, and Cube-Single use [LeWM datasets](https://huggingface.co/collections/quentinll/lewm). The upstream [data collection scripts](https://github.com/galilai-group/stable-worldmodel/tree/main/scripts/data) are provided by stable-worldmodel.

Run the preparation commands from the repository root after installing `.[envs]`.

## Required filenames

The supplied configurations expect the following files under `datasets/` (or `$STABLEWM_HOME/datasets` when using another root):

| Task / config | Training dataset | Planning evaluation dataset |
| --- | --- | --- |
| TwoRoom / `tworoom` | `tworoom.h5` | `tworoom_planning_o100.h5` |
| Reacher / `reacher` | `reacher.h5` | `reacher_planning_o100.h5` |
| Push-T / `pusht` | `pusht_expert_train.h5` | `pusht_planning_o100.h5` |
| Cube-Single / `cube` | `cube_single_expert.h5` | `cube_planning_o100.h5` |
| Sokoban-Long / `sokobanlong` | `sokoban_long_10x10_2box_mixed.h5` | `sokobanlong_planning_o100.h5` |

The training configurations use the training files; planning configurations use the `*_planning_o100.h5` files.

## Preparing offset-100 evaluation data

`scripts.plan.prepare_eval_data` builds an independent planning dataset from an existing HDF5 corpus. It preserves the fixed 200 evaluation tasks recorded in [task_definitions](../scripts/plan/task_definitions/), includes the complete episodes containing those tasks, and stores normalizers fitted on the statistics corpus.

Preparation uses the original corpus's episode order, row layout and environment seeds together with the supplied task definitions.

For TwoRoom:

```bash
python -m scripts.plan.prepare_eval_data \
  --task tworoom \
  --source datasets/tworoom.h5 \
  --output datasets/tworoom_planning_o100.h5
```

For the remaining continuous-action tasks:

```bash
python -m scripts.plan.prepare_eval_data \
  --task reacher \
  --source datasets/reacher.h5 \
  --output datasets/reacher_planning_o100.h5

python -m scripts.plan.prepare_eval_data \
  --task pusht \
  --source datasets/pusht_expert_train.h5 \
  --output datasets/pusht_planning_o100.h5

python -m scripts.plan.prepare_eval_data \
  --task cube \
  --source datasets/cube_single_expert.h5 \
  --output datasets/cube_planning_o100.h5
```

These examples use the original source corpus for normalization statistics.

## Sokoban-Long

Sokoban-Long requires a separate evaluation source and the original full statistics corpus. The default planning configuration uses full episodes with `eval.goal_offset_steps=100`. Prepare data using the matching `sokoban_long_eval_source.h5` and the full-episode task definition:

```bash
python -m scripts.plan.prepare_eval_data \
  --task sokobanlong \
  --source datasets/sokoban_long_eval_source.h5 \
  --stats-source datasets/sokoban_long_10x10_2box_mixed.h5 \
  --benchmark scripts/plan/task_definitions/sokobanlong_full_episodes_o100.json \
  --mode full_episodes \
  --output datasets/sokobanlong_planning_o100.h5

python -m scripts.plan.eval_wm -cn sokobanlong
```

An alternative paired source contains exactly 200 two-row episodes: a start and a goal per episode. For that source, use `--mode paired`, the supplied `sokobanlong_o100.json` task definition, and a separate statistics corpus. When evaluating the resulting file, set `eval.goal_offset_steps=1` because the goal is the next stored row:

```bash
python -m scripts.plan.eval_wm -cn sokobanlong eval.goal_offset_steps=1
```

Paired storage represents a start/goal distance of 100 environment steps with two consecutive rows.

## Paths and outputs

To store prepared data under another root, pass that root explicitly:

```bash
python -m scripts.plan.prepare_eval_data \
  --task tworoom \
  --source "$STABLEWM_HOME/datasets/tworoom.h5" \
  --output "$STABLEWM_HOME/datasets/tworoom_planning_o100.h5"
```

The planning evaluator reads datasets from `$STABLEWM_HOME/datasets` (the repository's `datasets/` directory by default). Prepared files contain task metadata and full-corpus normalization statistics used by the evaluator. Planning results are written to the relative path in `output.filename`, normally `outputs/<task>_o100.json` under the current directory.
