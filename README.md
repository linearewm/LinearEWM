# LinearEWM

**Linear-Time Action-Conditioned Embodied World Model as Robot Simulator**

[Project page](https://linearewm.github.io/LinearEWM/) · [Paper](https://arxiv.org/abs/2612.10559) · [Video demonstrations](https://linearewm.github.io/LinearEWM/#rollouts) · [Policy results](https://linearewm.github.io/LinearEWM/#results)

Hongyu Yan, Jiahang Cao, Bin Li, Hang Lai, Hangjun Ye, Tao Kong, Xinghang Li, and Yadong Mu

## Overview

LinearEWM predicts what a robot will see after it executes a sequence of actions. Given the current camera observations, end-effector poses, and gripper states, it generates synchronized video from the head camera and both wrist cameras. A policy can use these predicted observations to choose its next actions, forming a closed loop.

- **Multiview action control.** Robot Action Positional Embedding (RPE) encodes each wrist's pose relative to the anchor frame. Per-frame Plücker rays capture camera motion within each latent step.
- **Fast video generation.** With four-step distribution matching distillation (DMD), the Sana Video 2.0 variant denoises 40 frames at 480p in about one second on a single RTX 4090.

The [project page](https://linearewm.github.io/LinearEWM/) shows rollouts on RoboTwin, LIBERO, and a physical robot, along with comparisons of [inference speed](https://linearewm.github.io/LinearEWM/#speed), [video quality](https://linearewm.github.io/LinearEWM/#benchmark), and [policy success rates](https://linearewm.github.io/LinearEWM/#results).

## Release status

This release includes the project overview and video demonstrations. Training code, inference code, and model weights remain private.

## Citation

```bibtex
@article{yan2026linearewm,
  title={LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator},
  author={Yan, Hongyu and Cao, Jiahang and Li, Bin and Lai, Hang and Ye, Hangjun and
          Kong, Tao and Li, Xinghang and Mu, Yadong},
  journal={arXiv preprint arXiv:2612.10559},
  year={2026}
}
```
