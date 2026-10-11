<h1 align="center">Dual-WM</h1>

<h3 align="center">Beyond a Single Latent Space:<br>A Dual-Latent World Model for Long-Horizon Planning</h3>

<p align="center">
  <a href="https://arxiv.org/abs/2609.37644"><img src="https://img.shields.io/badge/arXiv-2609.37644-b31b1b?logo=arxiv" alt="Paper on arXiv"></a>
  <a href="https://arxiv.org/pdf/2609.37644"><img src="https://img.shields.io/badge/Paper-PDF-blue" alt="Paper PDF"></a>
  <a href="https://huggingface.co/Delin1001/Dual-WM-Checkpoints"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Checkpoints-ffd21e" alt="Pretrained checkpoints on Hugging Face"></a>
</p>

<p align="center">
  Delin Zhao · Zhengrong Yue · Shaobin Zhuang · Junlin He · Xiaoyu Chen<br>
  Zikang Wang · Yuxin Liu · Limin Wang · Yali Wang
</p>

<p align="center">
  NJU &nbsp;·&nbsp; SIAT, CAS &nbsp;·&nbsp; SJTU &nbsp;·&nbsp; SUAT
</p>

<p align="center">
  <img src="assets/intro.png" width="900" alt="Dual-WM overview: goal-cost concentration and recursive rollout drift in a single latent space; latent-space diagnostics; high-level route planning with low-level local execution.">
</p>

**Figure 1.** Overview of the long-horizon planning problem and our dual-latent solution. (a) Two failure modes in a single latent space: goal costs collapse for distant states, and recursive rollouts drift from the ground-truth future. (b) Latent-space diagnostics: the high-level space preserves task-distance contrast, while weighted rollout training reduces multi-step prediction error relative to one-step teacher forcing. (c) Dual-WM assigns coarse route planning to a high-level latent and precise local execution to a low-level latent.

## Abstract

Latent world models often struggle with long-horizon planning, even when their short-term predictions are accurate. Prediction errors accumulate during recursive rollout, while distance concentration in high-dimensional latent spaces can weaken the distinction between states at different distances from a goal. We introduce the Dual-Latent World Model (Dual-WM), which separates local execution from long-range planning through two distinct state representations and dynamics models. The low-level model captures fine-grained action-conditioned transitions, while the high-level model uses learned macro-actions to plan over longer temporal spans. We further propose Long-Horizon Representation Learning with Weighted Rollout (LoRe), which supervises self-generated predictions at both levels. Motivated by an analysis of recursive error propagation, LoRe uses exponential horizon weights with separate decay rates to balance multi-step supervision at each temporal scale. During planning, the high-level model generates latent subgoals, and the low-level model refines them into actions for precise execution. We evaluate from-scratch Dual-WM on five goal-conditioned visual control tasks against the task-wise strongest baselines without actor-guided proposals. At goal offsets of 50 and 100 environment steps, mean success increases from 75.9% to 84.4% and from 61.4% to 69.5%, respectively. At offset 100, Dual-WM outperforms these baselines on all five tasks and improves mean success over LeWM by 30.8 percentage points. Ablations and supporting analyses provide evidence that the proposed design learns more informative state representations for goal evaluation and improves consistency under recursive prediction. These results highlight the value of separating temporal roles and training across multiple horizons for reliable latent planning.

## Getting started

This repository contains the core Dual-WM training and planning implementation for **TwoRoom, Reacher, Push-T, Cube-Single, and Sokoban-Long**.

- **Evaluate pretrained models:** [install](#installation), [prepare evaluation data](#data), [download checkpoints](#pretrained-checkpoints), then [run planning](#offset-100-evaluation).
- **Train your own models:** [prepare training data](docs/data.md), then follow the [two-stage training example](#training).
- **Read or cite the work:** [paper](https://arxiv.org/abs/2609.37644) · [citation](#citation).

All commands below run from the repository root in a Bash-compatible shell. The supplied training and planning configurations use CUDA.

## Installation

Use Python **3.10 or newer** with CUDA-enabled PyTorch.

```bash
git clone https://github.com/DeLin1001/Dual-WM-Official.git
cd Dual-WM-Official
python -m pip install -e ".[envs]"
```

Data and checkpoints are stored under `datasets/` and `checkpoints/`. Set the working paths from the repository root:

```bash
export STABLEWM_HOME="$PWD"
export DUALWM_CHECKPOINT_DIR="$PWD/checkpoints"
```

## Data

TwoRoom, Reacher, Push-T, and Cube-Single use data from [LeWM](https://github.com/lucas-maes/le-wm#data).

[Download datasets](https://huggingface.co/collections/quentinll/lewm) · [Data collection code](https://github.com/galilai-group/stable-worldmodel/tree/main/scripts/data)

Place the HDF5 files under `datasets/`. The [data preparation guide](docs/data.md) provides task filenames and evaluation-data preparation commands, including Sokoban-Long.

## Pretrained checkpoints

The five task checkpoints are available on [Hugging Face](https://huggingface.co/Delin1001/Dual-WM-Checkpoints). Download and extract them into the default locations:

```bash
curl -L --fail --retry 3 \
  "https://huggingface.co/Delin1001/Dual-WM-Checkpoints/resolve/main/dual-wm-checkpoints.tar.gz?download=true" \
  -o dual-wm-checkpoints.tar.gz
mkdir -p checkpoints
tar -xzf dual-wm-checkpoints.tar.gz -C checkpoints --strip-components=1
```

| Task | Config name | Pretrained checkpoint |
| --- | --- | --- |
| TwoRoom | `tworoom` | `checkpoints/TwoRoomCPT/TwoRoomCPT.pt` |
| Reacher | `reacher` | `checkpoints/ReacherCPT/ReacherCPT.pt` |
| Push-T | `pusht` | `checkpoints/PushTCPT/PushTCPT.pt` |
| Cube-Single | `cube` | `checkpoints/CubeCPT/CubeCPT.pt` |
| Sokoban-Long | `sokobanlong` | `checkpoints/SokobanLongCPT/SokobanLongCPT.pt` |

Each task directory contains the model weights and `config.json`.

## Offset-100 evaluation

With the required evaluation data and pretrained checkpoints in place, run:

```bash
python -m scripts.plan.eval_wm -cn tworoom
```

This evaluates 200 tasks at a goal offset of 100 environment steps and saves results to `outputs/tworoom_o100.json`.

Evaluate the other tasks with their corresponding configuration names:

```bash
python -m scripts.plan.eval_wm -cn reacher
python -m scripts.plan.eval_wm -cn pusht
python -m scripts.plan.eval_wm -cn cube
python -m scripts.plan.eval_wm -cn sokobanlong
```

Results are saved to `outputs/<task>_o100.json`.

## Training

Training proceeds in two stages: first train the low-level model, then initialize high-level training from its final checkpoint. With the task's training dataset under `$STABLEWM_HOME/datasets`, run:

```bash
task=tworoom
python -m scripts.train.dual_wm -cn "$task" stage=low
python -m scripts.train.dual_wm -cn "$task" stage=high \
  init_from="$STABLEWM_HOME/checkpoints/low_${task}/weights_final.pt"
```

Set `task` to `tworoom`, `reacher`, `pusht`, `cube`, or `sokobanlong`. Models are saved under `$STABLEWM_HOME/checkpoints/low_<task>/` and `high_<task>/`.

To evaluate a model trained with the commands above, supply its checkpoint explicitly:

```bash
python -m scripts.plan.eval_wm -cn "$task" \
  policy="$STABLEWM_HOME/checkpoints/high_${task}/weights_final.pt" \
  output.filename="outputs/${task}_o100_trained.json"
```

## Citation

If you use Dual-WM in your research, please cite:

```bibtex
@article{zhao2026dualwm,
  title   = {Beyond a Single Latent Space: A Dual-Latent World Model
             for Long-Horizon Planning},
  author  = {Zhao, Delin and Yue, Zhengrong and Zhuang, Shaobin
             and He, Junlin and Chen, Xiaoyu and Wang, Zikang
             and Liu, Yuxin and Wang, Limin and Wang, Yali},
  journal = {arXiv preprint arXiv:2609.37644},
  year    = {2026},
  url     = {https://arxiv.org/abs/2609.37644}
}
```

## Acknowledgements and license

This implementation builds on [stable-worldmodel](https://github.com/galilai-group/stable-worldmodel) and [LeWM](https://github.com/lucas-maes/le-wm).

[MIT License](LICENSE) · [Acknowledgements](NOTICE.md)
