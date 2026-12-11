# Spontaneous Symmetry Breaking in Generative Diffusion Models

本项目基于 Gabriel Raya 和 Luca Ambrogioni 在 NeurIPS 2023 发表的论文及其公开实现，包含一项 CIFAR-10 图像生成复现和两项对称性破缺拓展实验。[论文](https://arxiv.org/abs/2305.19693v3) · [原作者代码](https://github.com/gabrielraya/symmetry_breaking_diffusion_models)

## 实验结果

| 实验 | 主要结果 | 材料 |
|---|---|---|
| CIFAR-10 上的高斯晚初始化（GLS） | 从同一起点 500 运行 10 步 DDIM，普通初始化的 FID 为 17.8862，GLS 为 16.2674。论文在该设置下分别报告 17.98 和 15.98。 | [实验记录与样本图](results/ddpm_cifar10/ddim10_s500/NOTES.md) · [Notebook](coursework/cifar10_ddim10_s500.ipynb) |
| 对称三点模型中原点的局部稳定性 | 在两点之间加入一个等权中心点后，原点在 θ≈0.808876 时失稳，在 θ≈0.885393 时恢复稳定。θ=0.95 时，中心势阱与两侧势阱共存。 | [实验记录与势能图](results/three_point_stability/NOTES.md) · [Notebook](coursework/three_point_stability.ipynb) |
| 二维多边形模型的稳定方向 | 正方形和正八边形的原点均在 θ≈0.786151 时失稳。θ=0.92 时，两组分别有 4 个和 8 个势阱，近原点角向势差的拟合幂次分别为 3.97 和 7.97。 | [实验记录与方向分布图](results/polygon_direction_selection/NOTES.md) · [Notebook](coursework/polygon_direction_selection.ipynb) |

### 三点模型中重新出现的中心势阱

![三点模型的势能曲线与驻点分岔图同步变化，显示中心势阱的失稳和恢复。](results/three_point_stability/stability.gif)

沿右图中原点所在的水平线观察。θ 越过 0.808876 后，实线变为虚线，原点由势阱变为势垒。θ 越过 0.885393 后，这条线重新变实。此时左图的中心圆点重新出现，两侧的势阱也继续存在。

### 正方形与正八边形的势阱分岔

![上方并排展示正方形和正八边形的二维势能，下方竖线标出当前去噪参数和两组势阱半径。](results/polygon_direction_selection/direction_selection.gif)

两图使用相同的坐标和色阶，深蓝色表示低势能。随着下方竖线越过共同临界点 θ≈0.786151，中心势阱失稳。金色圆点标出每个时刻的势阱，随后分别沿正方形的 4 个顶点方向和正八边形的 8 个顶点方向向外分开。

复现实验所需的环境与运行步骤见[复现指南](coursework/README.md)。CIFAR-10 模型权重可从本仓库的 Release 下载。[下载检查点（572 MB）](https://github.com/z1589020305-rgb/symmetry_breaking_diffusion_models/releases/download/cifar10-weights-v1/checkpoint_16.pth)

## 原论文与官方实现

以下内容来自原作者，介绍论文提出的方法、训练流程和基准结果。[作者的视频讲解](https://www.youtube.com/watch?v=IG0NNE9bpWU)

<details>
<summary>展开原作者的英文项目说明</summary>

---

<p align="justify">
We show that the dynamics of diffusion models exhibit a "spontaneous symmetry breaking" phenomenon, dividing the generative dynamics
in two distinct phases: 1) A linear steady-state dynamics around a central fixed-point and 2) an attractor dynamics directed
towards the data manifold. These two "phases" are separated by the change in stability of the central fixed-point, with the
resulting window of instability being responsible for the diversity of the generated samples. In an intuitive sense, the dynamics of a generated sample passes from a phase of equal potentiality,
where any (synthetic) datum could be generated, to a denoising phase where the (randomly) "selected" datum is fully denoised.
An overview of spontaneous symmetry breaking in diffusion models is illustrated in the figure below:
</p> 

<p float="center">
  <img src="./imgs/main_image_hq.png" alt="Image 1" style="width:100%">
</p>

<p align="justify">
This phenomenon is clearly observable in the one-dimensional case. A symmetry-breaking event, marked by a significant change in the potential well's shape, occurs upon reaching a critical value. This triggers a split in the potential well, signifying a shift in the dynamics and effectively illustrating these two generative phases.
</p>
<p align="center">
  <img src="./imgs/one-dimensional.gif" alt="Image 1" width="75%" />
</p>
<p align="justify">
Our findings challenge the current dominant conception that the generative process of diffusion models is
essentially comprised of a single denoising phase. In particular, we show that
an accurate simulation of the early dynamics does not significantly contribute to the final generation, since early fluctuations
are reverted to the central fixed point. To leverage this insight, we propose a Gaussian late initialization scheme, which 
significantly improves model performance, achieving up to 3x FID improvements on fast samplers, while also increasing sample
diversity, e.g. racial composition of generated CelebA images (samples below for 5 denoising steps), as illustrated below: 
</p> 

<p float="center">
  <img src="./imgs/ddim_samples_diversity_5_800_tc_4.png" alt="Image 1" style="width:40%">
  <img src="./imgs/gslddim_samples_diversity_5_500_tc_4.png" alt="Image 2" style="width:40%">
  <img src="./imgs/diversity_plot.png" alt="Image 3" style="width:18%">
</p>

Our work offers a new way to understand the generative dynamics of diffusion models that has the potential to bring 
about higher performance and less biased fast-samplers.

## Demostrations and tutorials

To facilitate your understanding of the phenomenon of spontaneous symmetry breaking in diffusion models, we have provided the following examples.

|                                                            Link                                                             | Description                                                                    |
|:---------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------|
|         [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](./notebooks/1d_example.ipynb)          | Symmetry Breaking in 1D diffusion model                                        |
| [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ONQgBFye2MF9YSHszNvYApzqKYmh_JpA?usp=sharing) | Load our pretrained checkpoints and play with our Gaussian late initialization |
 


## Requirements

### Dependencies 

To install requirements:

```setup
pip install -r requirements.txt
```

You can directly train and evaluate the model on your particular data following the commands below. However, 
for merely reproducing the results on the paper using the pretrained models, please refer to the section [Pre-trained Models](#pre-trained-models)

### Training
To train the diffusion model on e.g., CIFAR10, run this command:

```train
python main.py --workdir="./results/ddpm_cifar10" --config="configs/ddpm/cifar10.py" --mode="train"
```

>📋  To train the model on other dataset, just replace the config file and the corresponding workdir
> For MNIST for example `python main.py --workdir="./results/ddpm_mnist" --config="configs/ddpm/mnist.py" --mode="train"`
> For CelebA 64x64 : `python main.py --workdir="./results/ddpm_celeba64" --config="configs/ddpm/celeba64.py" --mode="train"`

This will train a model using the configuration found in `configs/ddpm/XXXXX.py`. During training, the validation batch size is 
the same as the training batch size.

### Evaluation

#### Get Stats Files

To evaluate the trained model we first need to obtain the stats files, you can download the files [here]()
or by running the following command:

```eval
 python main.py --config="configs/ddpm/cifar10.py" --mode="fid_stats"
```

### FID scores

```eval
 python main.py --config="configs/ddpm/cifar10.py" --mode="fid_stats"
```



## Pre-trained Models
You can immediately use our pre-trained models by downloading the corresponding files using the links below:



| Checkpoint path                                                                                                              | FID  | 
|:-----------------------------------------------------------------------------------------------------------------------------|:----:|
| [`results/checkpoints/ddpm_cifar10/`](https://drive.google.com/file/d/102EdTmv3WQIuUAOItr00HF0ax1oz3Xa7/view?usp=drive_link) | 3.08 | 
| [`results/checkpoints/ddpm_celeba64/`](https://drive.google.com/file/d/1-y-lZ4ujmtbebKEpoRtZllEripKuvnbR/view?usp=sharing)   | 3.2  | 





Make sure to download the following files for evaluation

| File        | location                                    | Description                                                                      |
|-------------|---------------------------------------------|----------------------------------------------------------------------------------|
| Stats files | `assets/stats`                              | Files contating the statistics (mean, and covariance) for evaluating FID scores. |
| Checkpoints | `results/checkpoints/ddpm_xxxx/checkpoints` | Trained diffusion model checkpoint.                                              |

where `xxxx` is the name of the dataset.


## Results



### Boosting performance of fast samplers 

| Dataset         | n   | **gls-DDPM** | DDPM   | gls-DDIM | DDIM   | gls-PNDM | PNDM   |
|-----------------|-----|----------|--------|----------|--------|----------|--------|
| **MNIST**       | 10  | **4.21**     | 6.75   | **2.44**     | 4.46   | **5.02**     | 14.36  |
|                 | 5   | **6.95**     | 13.25  | **6.95**     | 13.25  | **5.11**     | 21.22  |
|                 | 3   | **11.92**    | 42.63  | **11.92**    | 42.63  | **38.23**    | 154.89 |
| **CIFAR10**     | 10  | **28.77**    | 43.35  | **15.98**    | 19.79  | **5.90**     | 8.35   |
|                 | 5   | **42.46**    | 84.82  | **26.36**    | 44.61  | **9.55**     | 13.77  |
|                 | 3   | **57.03**    | 146.95 | **42.31**    | 109.37 | **34.20**    | 103.11 |
| **CelebA32**    | 10  | **11.05**    | 26.79  | **7.27**     | 11.37  | **2.88**     | 4.92   |
|                 | 5   | **14.79**    | 40.92  | **10.83**    | 23.45  | **4.2**      | 6.61   |
|                 | 3   | **18.93**    | 59.75  | **16.24**    | 45.34  | **28.60**    | 235.87 |
| **Imagenet64**  | 10  | **57.31**    | 65.68  | **36.25**    | 38.21  | **27.9**     | 28.27  |
|                 | 5   | **75.11**    | 99.99  | **52.11**    | 68.21  | **33.35**    | 34.86  |
|                 | 3   | **91.69**    | 145.71 | **76.92**    | 126.3  | **50.92**    | 70.58  |
| **CelebA64**    | 10  | **23.79**    | 36.66  | **15.82**    | 19.37  | **6.80**     | 8.03   |
|                 | 5   | **31.24**    | 48.38  | **22.06**    | 28.51  | **9.26**     | 10.26  |
|                 | 3   | **37.05**    | 62.18  | **29.96**    | 50.304 | **51.72**    | 171.75 |
<div style="text-align: justify">
Table 1: Summary of findings regarding image generation quality, as measured by FID scores.
The performance of the stochastic DDPM sampler is compared to the deterministic DDIM and
PNDM samplers in the vanilla case, as well as our Gaussian late start initialization scheme
denoted as “gls”. Results are presented for 3, 5, and 10 denoising steps (denoted as “n”) across
diverse datasets.
</div>

### Miscellaneous

**Acknowledgement** - This code implementation is partly based on the DDPM implementation by  [Song et al. (2021)](https://github.com/yang-song/score_sde_pytorch).

**Contact** - Feel free to reach out by sending an email to <g.raya@jads.nl> or opening an issue. Your feedback on what's working well or any issues you encounter is valuable!.
We are also curious about how you would use this in your project, so do let us know!


## References

Please consider citing our paper if you find the code helpful for your research.

```bib
@article{
    raya2023spontaneous,  
    title={Spontaneous symmetry breaking in generative diffusion models},  
    author={Gabriel Raya and Luca Ambrogioni},  
    year={2023},  
    journal={arXiv preprint arxiv:2305.19693}  
}
```

</details>
