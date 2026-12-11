# PiPER 双相机 π₀ 训练交接

这份训练包包含两套双相机仿真示教。检查点为第 3000 步靠近模型，两套训练都可用它初始化。

| 数据 | 示教流程 | 训练 / 留出 |
| --- | --- | --- |
| 04 夹取提起 | 靠近白块、对准、下伸、闭爪、提起并停稳 | 512 / 32 |
| 05 抓取入盒 | 靠近白块、对准、下伸、闭爪、提起短停、移向盒子、放入并松爪 | 175 / 25 |

## 下载并启动

到 [Releases](https://github.com/Yuelin1314/piper-pi0-training-05-200/releases/tag/v0.5.200) 下载所需的附件，放进同一个目录。代码和检查点可供两套训练共用。

### 05 抓取入盒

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

### 04 夹取提起

另下载 `04-full-trajectory-data.tar.part01`、`04-full-trajectory-data.tar.part02`、`SHA256SUMS.04.parts` 和 `SHA256SUMS.04`。

两套数据都要跑时，可复用已解压的代码和检查点。只跑 04 时，先下载 `01-code.tar.gz`、三份 `02-approach-checkpoint.tar.part*`、`SHA256SUMS.parts` 和 `SHA256SUMS`，执行下列初始化命令。

```bash
grep -E '  0[12]-' SHA256SUMS.parts | sha256sum -c
cat 02-approach-checkpoint.tar.part01 02-approach-checkpoint.tar.part02 02-approach-checkpoint.tar.part03 > 02-approach-checkpoint.tar
grep -E '  0[12]-' SHA256SUMS | sha256sum -c
mkdir -p piper_training/storage
tar -xzf 01-code.tar.gz -C piper_training
tar -xf 02-approach-checkpoint.tar -C piper_training/storage
```

在下载目录合并、校验并解压 04。首次运行时用 `setup.sh` 安装环境。

```bash
sha256sum -c SHA256SUMS.04.parts
cat 04-full-trajectory-data.tar.part01 04-full-trajectory-data.tar.part02 > 04-full-trajectory-data.tar
sha256sum -c SHA256SUMS.04
tar -xf 04-full-trajectory-data.tar -C piper_training/storage
cd piper_training
bash setup.sh
bash train.sh full-a check
bash train.sh full-a train 2>&1 | tee -a full-a.log
```

04 的 `full-a` 从靠近模型初始化，跑 3500 步，batch size 为 4。代码也提供从原始 π₀ 权重初始化的 `full-b`，该对照另外需要官方基础权重。

## 权重与使用条款

检查点包含基于 OpenPI π₀ 的 PiPER 靠近任务微调权重。使用或转分发 Gemma 衍生权重须遵守随附 Gemma Terms of Use 第 3.2 条及其中引用的用途限制。训练包内也保留了 OpenPI 的上游许可文件。
