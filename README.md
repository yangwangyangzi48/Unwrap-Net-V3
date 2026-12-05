linux 版本马上上线...

weights
https://pan.baidu.com/s/1R352hZQ-hvGEt1XBS_caMg 提取码: ywyw 

# Unwrap-Net-V3

> **Non-Commercial Use Only**  
> This codebase and pre-trained model weights are provided strictly for academic research and educational purposes. **Any commercial use is strictly prohibited.**

## Environment Setup

```bash
pip install -r requirements.txt
```

- **Python version**: Python >= 3.10 for source code; **Windows x64 + Python 3.14** is required for the compiled `.pyd` release package.
- Optional packages:
  - `pip install rasterio` to preserve GeoTIFF CRS/affine transform metadata.
  - `pip install h5py` to read `.h5` / `.hdf5` datasets (including OPERA L2 CSLC-S1).

## Supported Input Formats

`infer.py` supports three input modes:

1. **Real-Valued Wrapped Phase Files (`--phase-path` or `--input`)**
   - **TIFF (`.tif` / `.tiff`)**: 2D real wrapped phase in radians (3D multi-band takes band 0).
   - **NPY (`.npy`)**: 2D real wrapped phase array.
   - **NPZ (`.npz`)**: Keys `noisy_wrapped_phase`, `wrapped_phase`, `phase`, `psi`, or `arr_0` (plus optional `coherence`, `amplitude`/`interferogram_mag`/`slc_amplitude`, `valid_mask`, `unwrapped_phase`).
   - **MAT (`.mat`)**: MATLAB matrix file containing `noisy_wrapped_phase`, `wrapped_phase`, `phase`, `psi`, or first 2D numeric array.
   - **HDF5 (`.h5` / `.hdf5`)**: Real phase dataset (specify path via `--dataset` if needed).
   - Options: `--phase-in-degrees` (convert degrees to radians), `--nodata <val>`, `--coherence-path`, `--amplitude-path`, `--mask-path`.

2. **Single Complex Interferogram (`--phase-path` or `--input`)**
   - Complex `.tif` / `.tiff`, `.npy`, `.npz`, `.mat`, `.h5` / `.hdf5` (`np.iscomplexobj` is auto-detected; extracts `angle` as wrapped phase and `abs` as amplitude).
   - Two-band real I/Q raster `(H, W, 2)` or `(2, H, W)` when `--iq` is passed (`I + 1j * Q`).

3. **Coregistered Complex SLC Master/Slave Pair (`--slc MASTER SLAVE`)**
   - Computes interferometric wrapped phase `angle(master * conj(slave))` in `[-π, π)` and geometric-mean amplitude automatically.
   - Supports **complex TIFF (`.tif`/`.tiff`)**, **two-band I/Q TIFF (`.tif`/`.tiff`)**, **`.npy`**, **`.npz`** (`slc` + optional `valid_mask`), **`.mat`**, and **`.h5`/`.hdf5`** (auto-detects `data/VV`, `slc`, etc., or use `--dataset`).

## Quick Start (CLI)

```bash
# 1. Inspect checkpoint metadata and validation metrics
python infer.py --info

# 2. Run built-in synthetic self-test (256x256 single-tile & 640x640 MST tiled)
python infer.py --demo --output-dir ./demo_out

# 3. Unwrap a file or batch directory (.npz/.tif/.npy/.mat/.h5)
python infer.py --input path/to/sample_or_dir --output-dir ./eval_out

# 4. Unwrap a wrapped phase raster with optional coherence
python infer.py --phase-path wrapped_phase.tif --coherence-path coherence.tif --output-dir ./real_out

# 5. Unwrap from a coregistered complex SLC pair
python infer.py --slc master.tif slave.tif --output-dir ./slc_out
```

## Python API Example

```python
import numpy as np
from infer import UnwrapNetV3Predictor

# Loads ./weights/Unwrap-Net-V3.pt (prefers EMA weights, auto-selects GPU/CPU)
predictor = UnwrapNetV3Predictor()

# Option A: unwrap numpy arrays directly
wrapped_phase = np.zeros((256, 256), dtype=np.float32)  # [-pi, pi) in radians
coherence = np.ones((256, 256), dtype=np.float32)       # [0, 1], optional
res = predictor.unwrap(wrapped_phase=wrapped_phase, coherence=coherence)

unwrapped_phase = res["unwrapped_phase"]        # (H, W) float32, NaN outside valid_mask
unbiased_coh    = res["unbiased_coherence"]     # (H, W) float32
soft_weight     = res["soft_weight_map"]        # (H, W) float32

# Option B: unwrap directly from any supported file or SLC pair
# res = predictor.unwrap_file("wrapped_phase.tif", coherence_path="coherence.tif")
# res = predictor.unwrap_slc_pair("master.tif", "slave.tif")
```

## Benchmark Validation Metrics (`weights/Unwrap-Net-V3.enc`)

Evaluated on 1,500 validation samples (`epoch = 184`, `best_score = 1.2050`):
- `all_rmse`: `0.8276 rad` (`>pi`: `3.38%`)
- `dense_rmse`: `1.4505 rad` (`>pi`: `7.15%`)
- `low_coh_rmse`: `0.9855 rad` (`>pi`: `4.05%`)
- `hard_coupled_rmse`: `1.5824 rad` (`>pi`: `7.89%`)
- `grad_rmse`: `0.0627 rad/px`

---

# Unwrap-Net-V3（中文说明）

> **使用声明（Non-Commercial Use Only）**  
> 本代码库及预训练模型权重仅限学术研究与学习交流使用，**禁止用于任何商业用途**。

## 环境安装

```bash
pip install -r requirements.txt
```

- **Python 版本要求**：源码运行需 Python >= 3.10；**防破解编译版（`.pyd`）需在 Windows 64 位 + Python 3.14 环境下运行**。
- 可选扩展依赖：
  - `pip install rasterio`：用于保留 GeoTIFF 地理坐标系与仿射变换信息。
  - `pip install h5py`：用于读取 `.h5` / `.hdf5` 数据（如 OPERA L2 CSLC-S1）。

## 支持的数据输入格式

`infer.py` 支持以下三类数据输入方式：

1. **实数缠绕相位文件（`--phase-path` 或 `--input`）**
   - **TIFF (`.tif` / `.tiff`)**：二维实数相位矩阵（弧度制；若为三维多波段默认取第 0 波段）。
   - **NPY (`.npy`)**：二维实数相位数组。
   - **NPZ (`.npz`)**：自动识别 `noisy_wrapped_phase`、`wrapped_phase`、`phase`、`psi` 或 `arr_0`（并可同时读取 `coherence`、`amplitude`/`interferogram_mag`/`slc_amplitude`、`valid_mask`、`unwrapped_phase`）。
   - **MAT (`.mat`)**：MATLAB 文件，自动识别上述相位键名或首个二维数值矩阵。
   - **HDF5 (`.h5` / `.hdf5`)**：实数相位数据集（可通过 `--dataset` 指定路径）。
   - 常用参数：`--phase-in-degrees`（角度制转弧度制）、`--nodata <值>`、`--coherence-path`、`--amplitude-path`、`--mask-path`。

2. **单幅复数干涉图（`--phase-path` 或 `--input`）**
   - 支持复数 `.tif`/`.tiff`、`.npy`、`.npz`、`.mat`、`.h5`/`.hdf5`（自动检测复数并提取 `angle` 作为缠绕相位、`abs` 作为幅度）。
   - 支持双波段实虚部 I/Q 栅格 `(H, W, 2)` 或 `(2, H, W)`：传入 `--iq` 参数即可按 `I + 1j * Q` 解析。

3. **配准复数 SLC 主从影像对（`--slc MASTER SLAVE`）**
   - 自动计算干涉相位 `angle(master * conj(slave))`（规范化至 `[-π, π)`）与几何平均幅度。
   - 支持 **复数 TIFF (`.tif`/`.tiff`)**、**双波段 I/Q TIFF (`.tif`/`.tiff`)**、**`.npy`**、**`.npz`**（`slc` 及可选 `valid_mask`）、**`.mat`** 及 **`.h5`/`.hdf5`**（自动识别 `data/VV`、`slc` 等数据集，或通过 `--dataset` 指定）。

## 快速测试（命令行）

```bash
# 1. 查看权重信息与基准验证指标
python infer.py --info

# 2. 运行内置合成样例自测（同时测试 256x256 单图推理与 640x640 分块拼接）
python infer.py --demo --output-dir ./demo_out

# 3. 对单个样本或整个目录批量测试（支持 .npz/.tif/.npy/.mat/.h5，含真值时自动计算误差指标）
python infer.py --input path/to/sample_or_dir --output-dir ./eval_out

# 4. 对真实 InSAR 缠绕相位与相干性栅格解缠
python infer.py --phase-path wrapped_phase.tif --coherence-path coherence.tif --output-dir ./real_out

# 5. 对配准复数 SLC 主从影像对进行干涉解缠
python infer.py --slc master.tif slave.tif --output-dir ./slc_out
```

## Python 代码调用示例

```python
import numpy as np
from infer import UnwrapNetV3Predictor

# 默认加载 ./weights/Unwrap-Net-V3.pt（优先使用 EMA 权重，自动选择 GPU/CPU）
predictor = UnwrapNetV3Predictor()

# 方式 A：直接传入 numpy 数组
wrapped_phase = np.zeros((256, 256), dtype=np.float32)  # [-pi, pi) 弧度
coherence = np.ones((256, 256), dtype=np.float32)       # [0, 1]，可选
res = predictor.unwrap(wrapped_phase=wrapped_phase, coherence=coherence)

unwrapped_phase = res["unwrapped_phase"]        # 解缠相位 (H, W) float32，无效区为 NaN
unbiased_coh    = res["unbiased_coherence"]     # 去调制无偏相干性 (H, W)
soft_weight     = res["soft_weight_map"]        # 软分支切割权重 (H, W)

# 方式 B：直接读取任意受支持文件或 SLC 主从影像对
# res = predictor.unwrap_file("wrapped_phase.tif", coherence_path="coherence.tif")
# res = predictor.unwrap_slc_pair("master.tif", "slave.tif")
```

## 附：`weights/Unwrap-Net-V3.enc` 基准验证指标（1,500 组验证样本）

- `epoch`: `184`，`best_score`: `1.2050`
- `all_rmse`: `0.8276 rad`（`>pi`: `3.38%`）
- `dense_rmse`: `1.4505 rad`（`>pi`: `7.15%`）
- `low_coh_rmse`: `0.9855 rad`（`>pi`: `4.05%`）
- `hard_coupled_rmse`: `1.5824 rad`（`>pi`: `7.89%`）
- `grad_rmse`: `0.0627 rad/px`
