# 扩散模型中的对称性破缺

本作业用 CIFAR-10 生图复现一项已发表结果，再用一维对称三点分布研究原点失稳后能否恢复局部稳定。两项实验使用不同的可观测量，前者比较图像质量，后者直接测量势能和固定点的稳定性。

| 作业内容 | VS Code 中打开的 Notebook | 本机内核 |
|---|---|---|
| 附录表 4，CIFAR-10 普通初始化与 GLS | [cifar10_ddim10_s500.ipynb](cifar10_ddim10_s500.ipynb) | CIFAR-10 DDIM (GPU) |
| 对称三点模型的失稳与局部稳定性恢复 | [three_point_stability.ipynb](three_point_stability.ipynb) | 论文复现 (Python 3.10) |

## 在这台电脑上操作

在原来的 VS Code 仓库窗口中展开 `coursework`，点击相应 Notebook。两个内核已经注册。文件路径相对于 Git 仓库定位。新的运行结果写入**仓库同级**的 `复现结果` 文件夹，两项实验的本次结果和生图模型权重已归档在项目的 `results` 目录。

1. **查看已归档的生图结果。** 打开[本次图像实验笔记](../results/ddpm_cifar10/ddim10_s500/NOTES.md)即可查看真实 FID、两组预览和作者权重的来源。生图 Notebook 第 6 节也保存了这次的输出。在该节按 **Shift+Enter** 可以重读结果，本机工作目录有正式 JSON 时优先读取该文件，新的 clone 则读取项目归档。
2. **启动新现象实验。** 打开三点 Notebook，右上角选 **论文复现 (Python 3.10)**，点 **Run All**。先看论文两点模型的临界值自检，再查看三组曲率变号的位置和三点模型晚期的局部极小点。
3. **查看两项作业的实测结果。** CIFAR-10 普通初始化和 GLS 的 FID 分别为 17.8862 和 16.2674。三点模型的原点先在 θ≈0.808876 时失稳，再在 θ≈0.885393 时恢复局部稳定。实验笔记包含势能图、同方差对照和原始数据。[图像复现记录](../results/ddpm_cifar10/ddim10_s500/NOTES.md) · [三点实验记录](../results/three_point_stability/NOTES.md)

## 报告中回答的问题

**原论文结果。** 两组共用作者的 CIFAR-10 EMA 权重、起点 500、10 步确定性 DDIM 和同一批基础噪声。论文普通组 FID 为 17.98，GLS 组为 15.98，普通减 GLS 为 2.00。写出你实际得到的两个 FID、差值及与参考值的偏差。预览图用于展示样本。这个实验使用一个采样种子，FID 的差值反映这一次运行的效果。[论文附录表 4](https://papers.nips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Supplemental-Conference.pdf#page=17)

**新现象。** 原文一维实验使用等权的 −1 和 +1。在原点加入一个等权数据点后，三点仍然左右对称，中心附近的概率分布发生了变化。先检查原点曲率是否随去噪依次为正、负、正，再检查 θ=0.95 时是否同时存在中心势阱与一对侧势阱。用方差同为 2/3 的两点模型检验尺度变化的影响。写明哪些判断得到了数值支持，以及检验覆盖的 θ 区间。这里的“新”指本文的一维实验之外的具体问题。[论文第 3.1 节](https://proceedings.neurips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Paper-Conference.pdf#page=4)

## 从新的 fork 重跑

下列命令供新环境使用。从 Git 仓库根目录打开 VS Code 的 PowerShell，使用 Python 3.10。两种内核下面各有一套依赖。

<details>
<summary>CPU 内核和三点实验</summary>

```powershell
py -3.10 -m venv .venv
$cpuPy = '.\.venv\Scripts\python.exe'
& $cpuPy -m pip install "numpy==1.24.4" "scipy==1.10.1" "matplotlib==3.5.2" "matplotlib-inline==0.1.7" "ipykernel==6.29.5" "ipython==8.39.0"
& $cpuPy -m ipykernel install --user --name symmetry-repro --display-name "论文复现 (Python 3.10)"
```

打开三点 Notebook 并运行全部单元。它直接计算解析的高斯混合密度，使用 CPU，不消耗随机数。

</details>

<details>
<summary>GPU 内核、权重和首次正式 FID 运行</summary>

以下版本对应本机验证过的 Windows、NVIDIA CUDA 13.0 构建。[PyTorch 官方安装表](https://pytorch.org/get-started/previous-versions/)

```powershell
$work = Join-Path (Split-Path -Parent $PWD.Path) '复现结果\cifar10_ddim10_s500'
New-Item -ItemType Directory -Force -Path "$work\weights" | Out-Null
py -3.10 -m venv "$work\.venv"
$gpuPy = "$work\.venv\Scripts\python.exe"
& $gpuPy -m pip install "torch==2.11.0" "torchvision==0.26.0" --index-url https://download.pytorch.org/whl/cu130
& $gpuPy -m pip install "numpy==2.2.6" "scipy==1.15.3" "pillow==12.0.0" "ml-collections==1.1.0" "pytorch-fid==0.3.0" "tqdm==4.67.1" "ipykernel==7.2.0"
& $gpuPy -m ipykernel install --user --name cifar10-ddim500 --display-name "CIFAR-10 DDIM (GPU)"
```

生成模型通过 Git LFS 保存在 [results/ddpm_cifar10/checkpoints/checkpoint_16.pth](../results/ddpm_cifar10/checkpoints/checkpoint_16.pth)。从已上传权重的 fork 克隆后，在仓库根目录获取并校验文件。该检查点的 SHA-256 为 `664b249de556b4481a465bdc5ee429c23cc93ffe7b4a39932ca7055b4a50a9fc`。[Git LFS 说明](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage)

```powershell
git lfs install --local
git lfs pull --include="results/ddpm_cifar10/checkpoints/checkpoint_16.pth"
Get-FileHash -Algorithm SHA256 '.\results\ddpm_cifar10\checkpoints\checkpoint_16.pth'
```

也可以从作者链接下载 `checkpoints_cifar10.zip` 并放入 `$work`，按下方命令解压到兼容的工作目录。作者压缩包的 SHA-256 是 `81ace9fcfcc219bda15953c36e2267c7e18d884af1500c882a2b6add4367358a`。[作者的 CIFAR-10 权重](https://drive.google.com/file/d/102EdTmv3WQIuUAOItr00HF0ax1oz3Xa7/view)

```powershell
Get-FileHash -Algorithm SHA256 "$work\checkpoints_cifar10.zip"
Expand-Archive -LiteralPath "$work\checkpoints_cifar10.zip" -DestinationPath "$work\weights"
Test-Path "$work\weights\checkpoints\checkpoint_16.pth"
```

权重就绪后，在生图 Notebook 选择 GPU 内核，运行全部单元，先检查每组 16 张预览。第 5 节默认 `RUN_FID = False`。正式评估时改为 `True` 并只运行该节，再运行第 6 节读数。第一次将下载 CIFAR-10 以及 FID Inception 权重。真实参考使用训练集 50,000 张，普通和 GLS 各生成 50,000 张。拟合种子为 43，正式采样种子为 42。训练集使用 TorchVision 的固定顺序读取。

</details>
