# PiPER 双相机 π₀ 训练交接

这份训练包包含旧仿真中筛出的 200 条白块抓放示教，其中 175 条用于训练，25 条留出。示教覆盖靠近白块、对准、下伸、闭爪、提起短停、移向盒子、放入和松爪。检查点为第 3000 步靠近模型，用于初始化抓放训练。

## 下载并启动

到 [Releases](https://github.com/Yuelin1314/piper-pi0-training-05-200/releases/latest) 下载以下附件，放进同一个目录。

- `01-code.tar.gz`
- `02-approach-checkpoint.tar.part01`、`02-approach-checkpoint.tar.part02`、`02-approach-checkpoint.tar.part03`
- `05-pick-place-200-data.tar`
- `SHA256SUMS.parts`、`SHA256SUMS`

在 Ubuntu 里进入下载目录，校验并合并检查点，再解压启动。训练机需要 NVIDIA 驱动和 uv。

```bash
sha256sum -c SHA256SUMS.parts
cat 02-approach-checkpoint.tar.part01 02-approach-checkpoint.tar.part02 02-approach-checkpoint.tar.part03 > 02-approach-checkpoint.tar
sha256sum -c SHA256SUMS
mkdir -p piper_training/storage
tar -xzf 01-code.tar.gz -C piper_training
tar -xf 02-approach-checkpoint.tar -C piper_training/storage
tar -xf 05-pick-place-200-data.tar -C piper_training/storage
cd piper_training
bash setup.sh
bash train.sh pick-place-05-200 check
bash train.sh pick-place-05-200 train 2>&1 | tee -a pick-place-05-200.log
```

训练跑 3000 步，batch size 为 4，每 250 步保存检查点。按 Ctrl+C 后等待日志出现 `PAUSED`，下次运行相同的训练命令续训。

## 权重与使用条款

检查点包含基于 OpenPI π₀ 的 PiPER 靠近任务微调权重。使用或转分发 Gemma 衍生权重须遵守随附 Gemma Terms of Use 第 3.2 条及其中引用的用途限制。训练包内也保留了 OpenPI 的上游许可文件。
