# CIFAR-10 十步 DDIM 生图复现记录

复现目标为论文附录表 4 中起点 500 的普通初始化与高斯晚初始化（GLS）对照。两组使用相同的作者 EMA 权重和逐批配对的基础噪声。普通组从标准高斯出发，GLS 组用起点 500 的带噪训练图像估计均值与完整协方差，再变换同一批噪声。[论文附录表 4](https://papers.nips.cc/paper_files/paper/2023/file/d0da30e312b75a3fffd9e9191f8bc1b0-Supplemental-Conference.pdf#page=17)

| 项目 | 论文 FID | 本次 FID | 本次减论文 |
|---|---:|---:|---:|
| 普通初始化 | 17.98 | 17.8862 | -0.0938 |
| GLS | 15.98 | 16.2674 | +0.2874 |
| 普通减 GLS | 2.00 | 1.6189 | -0.3811 |

在这次配对采样中，GLS 将 FID 降低了 **1.6189**，变化方向与论文相同。 这个比较对应一个固定采样种子，数值保留四位小数。完整精度和运行设置见[原始结果](fid_ddim10_s500.json)。

## 两组预览

每组各 16 张 CIFAR-10 尺寸的图像，预览种子为 7。两幅拼图中相同位置使用相同的基础噪声。正式 FID 在全部生成图像的浮点像素上计算。

**普通初始化**

![普通初始化的 16 张图像](preview_plain.png)

**GLS 初始化**

![GLS 初始化的 16 张图像](preview_gls.png)

## 复现设置

- **模型**　作者的 CIFAR-10 DDPM EMA 检查点，训练步数 800,001。两种初始化共用下列一份文件。[项目内模型权重](../checkpoints/checkpoint_16.pth) · [作者原始下载](https://drive.google.com/file/d/102EdTmv3WQIuUAOItr00HF0ax1oz3Xa7/view)
- **权重 SHA-256**　`664b249de556b4481a465bdc5ee429c23cc93ffe7b4a39932ca7055b4a50a9fc`。
- **采样**　确定性 DDIM（η = 0），离散索引依次为 `[500, 444, 388, 333, 277, 222, 166, 111, 55, 0]`，每批 16 张。GLS 拟合种子 43，正式采样种子 42。
- **评分**　CIFAR-10 训练集 50,000 张作为真实参考，普通组和 GLS 组各生成 50,000 张。对两组使用相同的 FID Inception-v3 2048 维特征。TorchVision 按固定顺序读取训练集。
- **环境**　`torch 2.11.0+cu130`，`torchvision 0.26.0+cu130`。运行时仓库提交为 `3f08f9a9de492ece2b3b6e00399c2b0b162a9d5f`。

在仓库根目录打开 VS Code，查看生图 Notebook 的第 6 节即可阅读对照表和预览。需要重跑时按课程说明选择内核和加载权重。[生图 Notebook](../../../coursework/cifar10_ddim10_s500.ipynb) · [操作说明](../../../coursework/README.md)
