# 实验结果与复现方法

## CIFAR-10 图像生成

Raya 和 Ambrogioni 提出高斯晚初始化（Gaussian late start，GLS），用带噪训练图像的均值和协方差初始化反向扩散。本实验复现附录表 4 中起点同为 500 的两组结果。两组共享预训练权重、基础噪声与 10 步 DDIM 更新，各生成 50,000 张图像。Fréchet Inception Distance（FID）越低，生成图像与参照图像的特征分布越接近。

| 初始化方式 | 论文 FID | 复现 FID |
|---|---:|---:|
| 标准高斯 | 17.98 | 17.8862 |
| GLS | 15.98 | 16.2674 |

在这次固定种子的对照中，GLS 将 FID 降低了 **1.6189**，论文报告的降幅为 **2.00**。下列实验记录包含配对样本图、权重来源和完整精度的评估结果。[实验记录](../results/ddpm_cifar10/ddim10_s500/NOTES.md) · [采样与评估 Notebook](cifar10_ddim10_s500.ipynb) · [论文附录表 4](https://proceedings.neurips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Supplemental-Conference.pdf#page=17)

## 三点模型中原点的稳定性

论文第 3.1 节研究了等权两点数据 $\{-1,1\}$ 上原点的失稳。本实验在原点加入等权分量，检验原点在去噪后期能否重新稳定。随着 $\theta$ 增大，三点模型的原点在 **0.808876** 时失稳，在 **0.885393** 时恢复局部稳定。在 $\theta=0.95$ 时，势能在 $x\approx-0.992262,\ 0,\ +0.992262$ 处同时具有局部极小值。数据方差同为 $2/3$ 的两点对照在扫描区间 $0.02\leq\theta\leq0.98$ 内只失稳一次。[结果与势能图](../results/three_point_stability/NOTES.md) · [数值分析 Notebook](three_point_stability.ipynb) · [论文第 3.1 节](https://proceedings.neurips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Paper-Conference.pdf#page=4)

## 二维多边形模型的稳定方向

正方形和正八边形的等权顶点都位于单位圆上，两个模型具有相同的协方差。在两组原点的数值曲率同时于 θ≈0.786151 变号后，θ=0.82 和 θ=0.92 两个截面上分别出现 4 个和 8 个势阱。沿同一小圆周测得的角向势差随半径增长的拟合幂次为 3.97 和 7.97。旋转数据后，两组稳定方向均跟随顶点旋转。[实验记录与图](../results/polygon_direction_selection/NOTES.md) · [数值分析 Notebook](polygon_direction_selection.ipynb)

## 复现实验

三个 Notebook 均可直接阅读已保存的结果。重新计算时，在 VS Code 中打开 Git 仓库根目录。下列命令使用 Windows PowerShell 和 Python 3.10，图像采样使用 NVIDIA GPU，三点与多边形实验共用 CPU 环境。仓库的 `results/` 保存本次归档，新的运行输出写入与仓库同级的 `复现结果/`。

<details>
<summary>三点模型和多边形模型的 CPU 环境</summary>

```powershell
py -3.10 -m venv .venv
$cpuPy = '.\.venv\Scripts\python.exe'
& $cpuPy -m pip install "numpy==1.24.4" "scipy==1.10.1" "matplotlib==3.5.2" "matplotlib-inline==0.1.7" "ipykernel==6.29.5" "ipython==8.39.0"
& $cpuPy -m ipykernel install --user --name symmetry-repro --display-name "论文复现 (Python 3.10)"
```

在三点模型 Notebook 中选择上面注册的内核，运行全部单元。该实验确定性地计算高斯混合密度及其导数。输出包括 `stability.png`、[势能与驻点分岔动图](../results/three_point_stability/stability.gif)、`curvature.csv` 和 `stability.json`。

多边形模型使用同一内核。运行全部单元会生成势能图（PNG、PDF）、[势阱分岔动图](../results/polygon_direction_selection/direction_selection.gif)（GIF）、各半径的角向势差（CSV）及临界值与驻点（JSON）。

</details>

<details>
<summary>CIFAR-10 的 GPU 环境、模型权重与 FID 计算</summary>

本次采样使用以下 Windows 环境和支持 CUDA 13.0 的 PyTorch 构建。[PyTorch 官方安装表](https://pytorch.org/get-started/previous-versions/)

```powershell
$work = Join-Path (Split-Path -Parent $PWD.Path) '复现结果\cifar10_ddim10_s500'
New-Item -ItemType Directory -Force -Path "$work\weights" | Out-Null
py -3.10 -m venv "$work\.venv"
$gpuPy = "$work\.venv\Scripts\python.exe"
& $gpuPy -m pip install "torch==2.11.0" "torchvision==0.26.0" --index-url https://download.pytorch.org/whl/cu130
& $gpuPy -m pip install "numpy==2.2.6" "scipy==1.15.3" "pillow==12.0.0" "ml-collections==1.1.0" "pytorch-fid==0.3.0" "tqdm==4.67.1" "ipykernel==7.2.0"
& $gpuPy -m ipykernel install --user --name cifar10-ddim500 --display-name "CIFAR-10 DDIM (GPU)"
```

CIFAR-10 生成模型使用本仓库 Release 中的 `checkpoint_16.pth`。以下 PowerShell 命令在仓库根目录执行，校验 SHA-256 后将文件放入 Notebook 读取的位置。[下载模型权重（572 MB）](https://github.com/z1589020305-rgb/symmetry_breaking_diffusion_models/releases/download/cifar10-weights-v1/checkpoint_16.pth)

```powershell
$checkpointDir = '.\results\ddpm_cifar10\checkpoints'
New-Item -ItemType Directory -Force -Path $checkpointDir | Out-Null
$checkpoint = Join-Path $checkpointDir 'checkpoint_16.pth'
curl.exe --fail --location --retry 2 --output "$checkpoint.part" 'https://github.com/z1589020305-rgb/symmetry_breaking_diffusion_models/releases/download/cifar10-weights-v1/checkpoint_16.pth'
if ($LASTEXITCODE -ne 0) { throw '权重下载未完成，请重试。' }
if ((Get-FileHash -LiteralPath "$checkpoint.part" -Algorithm SHA256).Hash -ne '664b249de556b4481a465bdc5ee429c23cc93ffe7b4a39932ca7055b4a50a9fc') {
    throw '权重 SHA-256 校验失败，请重新下载。'
}
Move-Item -LiteralPath "$checkpoint.part" -Destination $checkpoint -Force
```

也可将原作者发布的 `checkpoints_cifar10.zip` 保存至 `$work`，再将其解压到 `$work/weights`。压缩包的 SHA-256 为 `81ace9fcfcc219bda15953c36e2267c7e18d884af1500c882a2b6add4367358a`。[作者的 CIFAR-10 权重](https://drive.google.com/file/d/102EdTmv3WQIuUAOItr00HF0ax1oz3Xa7/view)

```powershell
Get-FileHash -Algorithm SHA256 "$work\checkpoints_cifar10.zip"
Expand-Archive -LiteralPath "$work\checkpoints_cifar10.zip" -DestinationPath "$work\weights"
Test-Path "$work\weights\checkpoints\checkpoint_16.pth"
```

在图像生成 Notebook 中选择 GPU 内核，依次执行第 1–4 节可生成两组各 16 张的配对预览。第 5 节的 `RUN_FID` 默认为 `False`。复算完整 FID 时设为 `True`，运行第 5 节，再运行第 6 节读取对照表。首次执行会分别下载 CIFAR-10 数据和 FID Inception 权重。仅查看已有结果时，可以独立运行第 6 节。

</details>
