<h1 align="center">LoL-WM</h1>

<h3 align="center">A Latent-over-Latent World Model for Long-Horizon Planning</h3>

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
  <img src="assets/intro.png" width="900" alt="LoL-WM overview showing latent distance confusion, prediction error accumulation, and global planning with local control.">
</p>

**Figure 1. Long-horizon planning with LoL-WM.** (a) Two challenges: latent distances to the goal become nearly constant for distant states, and prediction errors accumulate over successive steps. (b) On TwoRoom data, our high-level space keeps latent distances increasing with true distance, and LoRe reduces multi-step prediction error compared with one-step training. (c) LoL-WM encodes a window of low-level states into a high-level state, plans a route through high-level subgoals, and uses low-level actions for precise execution.

## Abstract

Latent world models have shown great promise for visual planning and decision-making across navigation, manipulation, and game playing. However, existing latent world models struggle with long-horizon tasks due to *latent distance confusion* and *prediction error accumulation*. To address these challenges, we introduce the **Latent-over-Latent World Model (LoL-WM)**, which builds a high-level latent space over a low-level one, with the low level capturing local details and the high level capturing global information to alleviate latent distance confusion. To reduce prediction error accumulation, we design Long-Horizon Representation Learning with Weighted Rollout (LoRe), a multi-step recursive training method. Based on this framework, we further design Progressive Hierarchical Planning (PHP), which progressively transitions from high-level global planning to low-level local control. Across five visual control tasks evaluated under long-horizon settings, LoL-WM outperforms the strongest baselines on each task under comparable planning setups, achieving a 69.5% mean success rate and surpassing LeWM by 30.8 points.

## Getting started

This repository contains the core LoL-WM training and planning implementation for **TwoRoom, Reacher, Push-T, Cube-Single, and Sokoban-Long**.

- **Evaluate pretrained models:** [install](#installation), [prepare evaluation data](#data), [download checkpoints](#pretrained-checkpoints), then [run planning](#offset-100-evaluation).
- **Train your own models:** [prepare training data](docs/data.md), then follow the [training examples](#training).
- **Read or cite the work:** [paper](https://arxiv.org/abs/2609.37644) · [citation](#citation).

All commands below run from the repository root in a Bash-compatible shell. The supplied training and planning configurations use CUDA.

## Installation

Use Python **3.10 or newer** with CUDA-enabled PyTorch.

```bash
git clone https://github.com/DeLin1001/LoL-WM.git
cd LoL-WM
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

The five task checkpoints are available on [Hugging Face](https://huggingface.co/Delin1001/Dual-WM-Checkpoints).

<details>
<summary>Download and extract all five checkpoints</summary>

```bash
curl -L --fail --retry 3 \
  "https://huggingface.co/Delin1001/Dual-WM-Checkpoints/resolve/main/dual-wm-checkpoints.tar.gz?download=true" \
  -o dual-wm-checkpoints.tar.gz
mkdir -p checkpoints
tar -xzf dual-wm-checkpoints.tar.gz -C checkpoints --strip-components=1
```

</details>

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

With the task's training dataset under `$STABLEWM_HOME/datasets`, select the task configuration. Low-level training example:

```bash
task=tworoom
python -m scripts.train.dual_wm -cn "$task" stage=low
```

High-level training example:

```bash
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

If you use LoL-WM in your research, please cite:

```bibtex
@article{zhao2026lolwm,
  title   = {{LoL-WM}: A Latent-over-Latent World Model for Long-Horizon Planning},
  author  = {Delin Zhao and Zhengrong Yue and Shaobin Zhuang and
             Junlin He and Xiaoyu Chen and Zikang Wang and
             Yuxin Liu and Limin Wang and Yali Wang},
  journal = {arXiv preprint arXiv:2609.37644},
  year    = {2026},
  url     = {https://arxiv.org/abs/2609.37644}
}
```

## Acknowledgements and license

This implementation builds on [stable-worldmodel](https://github.com/galilai-group/stable-worldmodel) and [LeWM](https://github.com/lucas-maes/le-wm).

[MIT License](LICENSE) · [Acknowledgements](NOTICE.md)
