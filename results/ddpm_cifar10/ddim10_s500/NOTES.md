# CIFAR-10 上的高斯晚初始化

从扩散时间索引 500 开始，使用同一组模型权重和 10 步确定性 DDIM 更新，仅改变初始噪声的分布。普通初始化从标准高斯分布采样，高斯晚初始化（GLS）则用带噪训练图像估计该时刻的均值和完整协方差。复现目标是论文附录表 4 中起点相同的两项 FID。[论文附录表 4](https://proceedings.neurips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Supplemental-Conference.pdf#page=17)

## 结果

| 初始化方式 | 论文 FID | 复现 FID | 复现值减论文值 |
|---|---:|---:|---:|
| 标准高斯 | 17.98 | 17.8862 | −0.0938 |
| GLS | 15.98 | 16.2674 | +0.2874 |
| 普通组减 GLS 组 | 2.00 | 1.6189 | −0.3811 |

两组各生成 50,000 张图像。GLS 将 FID 降低了 **1.6189**，与论文中观察到的改善方向一致。这一差值来自单个配对采样种子。表内差值均按未舍入的复现值计算。[原始 FID 与实验配置](fid_ddim10_s500.json)

论文汇总表列出的普通 DDIM 分数 19.79 对应起点 900。上表选取附录表 4 的起点 500 列，两组采用相同的去噪起点。[论文附录表 4](https://proceedings.neurips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Supplemental-Conference.pdf#page=17)

## 配对样本

每组展示 16 张图像，预览种子为 7。两张拼图中相同位置的样本使用相同的基础噪声，因此可以逐对比较两种初始化产生的图像。

**标准高斯初始化**

![从标准高斯分布初始化的 16 张 CIFAR-10 图像](preview_plain.png)

**高斯晚初始化（GLS）**

![对同一批基础噪声应用 GLS 后生成的 16 张 CIFAR-10 图像](preview_gls.png)

## 方法与复现条件

- **生成模型。** 两组共享原作者的 CIFAR-10 DDPM 检查点，使用训练第 800,001 步的指数移动平均（EMA）权重。文件的 SHA-256 为 `664b249de556b4481a465bdc5ee429c23cc93ffe7b4a39932ca7055b4a50a9fc`。[本仓库 Release 权重](https://github.com/z1589020305-rgb/symmetry_breaking_diffusion_models/releases/download/cifar10-weights-v1/checkpoint_16.pth) · [作者发布的权重](https://drive.google.com/file/d/102EdTmv3WQIuUAOItr00HF0ax1oz3Xa7/view)
- **初始化与采样。** 在 CIFAR-10 训练集的 50,000 张图像上拟合 GLS，种子为 43。正式采样时两组均用种子 42，批量为 16。DDIM 取 $\eta=0$，依次使用索引 `[500, 444, 388, 333, 277, 222, 166, 111, 55, 0]`。
- **FID。** 真实参照为 CIFAR-10 训练集的全部 50,000 张图像。两组生成样本及真实图像均以 RGB 浮点像素输入同一 FID Inception-v3 网络，取 2048 维池化特征。TorchVision 按固定顺序读取训练集。
- **运行环境。** `torch 2.11.0+cu130`，`torchvision 0.26.0+cu130`。本次采样使用的仓库提交为 `3f08f9a9de492ece2b3b6e00399c2b0b162a9d5f`。

采样与评估代码位于 Notebook 第 1–5 节，第 6 节可独立读取结果表和样本图。[实验 Notebook](../../../coursework/cifar10_ddim10_s500.ipynb) · [复现指南](../../../coursework/README.md)
