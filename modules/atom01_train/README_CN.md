# ATOM01-Train

[![IsaacSim](https://img.shields.io/badge/IsaacSim-5.1.0-silver.svg)](https://docs.omniverse.nvidia.com/isaacsim/latest/overview.html)
[![Isaac Lab](https://img.shields.io/badge/IsaacLab-2.3.2-silver)](https://isaac-sim.github.io/IsaacLab)
[![RSL_RL](https://img.shields.io/badge/RSL_RL-3.3.0-silver)](https://github.com/leggedrobotics/rsl_rl)
[![Python](https://img.shields.io/badge/python-3.11-blue.svg)](https://docs.python.org/3/whatsnew/3.10.html)
[![Linux platform](https://img.shields.io/badge/platform-linux--64-orange.svg)](https://releases.ubuntu.com/22.04/)
[![Windows platform](https://img.shields.io/badge/platform-windows--64-orange.svg)](https://www.microsoft.com/en-us/)
[![License](https://img.shields.io/badge/license-BSD--3-yellow.svg)](https://opensource.org/licenses/BSD-3-Clause)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://pre-commit.com/)

[English](README.md) | [中文](README_CN.md)

## 概述

本仓库提供了使用 IsaacLab 训练足式机器人的工作流。它提供环境的高透明度和低重构难度，并使用 isaaclab 组件简化流程。代码库基于 IsaacLab 构建，支持 Sim2Sim 传输到 MuJoCo，并具有模块化架构，便于无缝定制和扩展。

**维护者**: 刘志浩
**联系方式**: ZhihaoLiu_hit@163.com

**主要特性:**

- `易于重组` 提供直接工作流程，允许精细定义环境逻辑。
- `隔离性` 在核心 Isaac Lab 仓库之外工作，确保开发工作保持自包含。
- `长期支持` 本仓库将随着 isaac sim 和 isaac lab 的更新而更新，并将长期支持。



## 安装

ATOM01-Train 基于最新版本的 IsaacSim/IsaacLab 构建，建议跟随 ATOM01-Train 的最新更新。

- 按照[安装指南](https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/index.html)安装 Isaac Lab。我们推荐使用 conda 安装，因为它简化了从终端调用 Python 脚本的过程。

- 独立于 Isaac Lab 安装克隆此仓库（即在 `IsaacLab` 目录之外）：

```bash
git clone https://github.com/Roboparty/atom01_train.git
```

- 使用已安装 Isaac Lab 的 python 解释器安装库：

```bash
cd atom01_train
git submodule update --init --recursive
cd robolab
pip install -e .
cd ..
cd rsl_rl
pip install -e .
cd ..
```

- 通过运行以下命令验证扩展是否正确安装，打印可用环境列表：

```bash
python robolab/scripts/tools/list_envs.py
```

## 用法

### 训练
```bash
python robolab/scripts/rsl_rl/train.py --task=Atom01-Flat --headless --logger=tensorboard --num_envs=8192
```

### 测试
```bash
python robolab/scripts/rsl_rl/play.py --task=Atom01-Flat --num_envs=1
```

### 任务说明与对应命令

> 下表给出每个任务的功能定位，以及可直接运行的训练和 Play 命令。

| 任务 | 功能说明 | 训练命令 | Play命令 |
|---|---|---|---|
| `Atom01-AttnEnc` | 注意力编码器感知任务（融合高度扫描等感知信息），用于提升复杂地形下的落脚与通过能力。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-AttnEnc --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-AttnEnc --num_envs=1` |
| `Atom01-Flat` | 基础平地/规则地形运动控制任务，适合作为基线训练。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-Flat --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-Flat --num_envs=1` |
| `Atom01-Rough` | 粗糙地形运动任务（启用地形感知），用于训练地形适应与鲁棒行走。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-Rough --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-Rough --num_envs=1` |
| `Atom01-Interrupt` | 干扰鲁棒任务（对部分关节施加中断/扰动），用于提升受扰动时稳定性。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-Interrupt --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-Interrupt --num_envs=1` |
| `Atom01-AMP` | AMP 模仿学习任务（结合运动数据先验），用于学习更自然的运动风格。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-AMP --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-AMP --num_envs=1` |
| `Atom01-AMP-Play` | AMP 演示配置（通常用于策略回放与可视化验证，默认更偏展示场景）。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-AMP-Play --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-AMP-Play --num_envs=1` |
| `Atom01-BeyondMimic` | BeyondMimic 轨迹跟踪任务（全身动作模仿），用于高保真动作复现。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-BeyondMimic --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-BeyondMimic --num_envs=1` |
| `Atom01-Getup-Mimic` | 起身专项模仿任务（如从地面恢复姿态），用于提升起身动作稳定性。 | `python robolab/scripts/rsl_rl/train.py --task=Atom01-Getup-Mimic --headless --logger=tensorboard --num_envs=8192` | `python robolab/scripts/rsl_rl/play.py --task=Atom01-Getup-Mimic --num_envs=1` |

### Sim2Sim
```bash
python robolab/scripts/mujoco/sim2sim_atom01.py --load_model "{exported/policy.pt model full path here}"
```

### 数据集准备
对于 AMP 和 BeyondMimic 获取数据集的工作流程, 请查看 [GMR](https://github.com/Roboparty/GMR).

通过GMR获得的数据集中的关节顺序与机器人的 URDF 和 XML 中的顺序一致，但这与 Isaac Lab 所使用的顺序不同。因此，我们需要准备一个包含关节映射信息的`.yaml`文件（如`scripts/tools/retarget/config/atom01.yaml`所示），并在训练前使用`scripts/tools/retarget/dataset_retarget.py`重新排序关节序列。


## 参考和致谢
本项目仓库建立在巨人的肩膀上。
* [IsaacLab](https://github.com/isaac-sim/IsaacLab)
* [rsl_rl](https://github.com/leggedrobotics/rsl_rl)
* [legged_gym](https://github.com/leggedrobotics/legged_gym)
* [legged_lab](https://github.com/zitongbai/legged_lab)
* [robot_lab](https://github.com/fan-ziqi/robot_lab)