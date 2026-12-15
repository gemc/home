---
layout: default
title: "CAD example"
permalink: /examples/basic/cad.html
lang: zh
human_reviewed: false
---

# CAD 示例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

本示例使用 GEMC CAD 工厂导入三个器官的 STL 网格，并模拟医学近距离放射治疗：将一个
**铱-192** 高剂量率（HDR）放射源放置*在肝脏内部*，各向同性地发射光子。每个器官都是一个
%%flux%% 灵敏探测器，因此会按器官记录沉积能量；`plot_dose.py` 将其转换为吸收剂量，并换算为
等效的 Ir-192 照射时间。

<br/>

## 快速开始

将示例复制到当前目录。要上传 CAD 定义、运行 200 个事例并生成 CSV 输出，再绘制各器官的剂量图：

{% include notes/example-copy-note.md example="basic/cad" %}

```shell
gemc-example basic/cad
cd cad
./cad.py
gemc cad.yaml -n=200
./plot_dose.py
```

<br/>

## 几何

几何以声明式方式定义在 `stls/cad__default.yaml` 中，并由 `cad.py` 上传到 `gemc.db`。

名为 %%stls%% 的 CAD 系统包含：

- %%heart_NIH3D%%，一个采用血液材料的心脏网格。
- %%respiratory_NIH3D%%，一个采用 %%G4_LUNG_ICRP%% 材料的半透明肺部网格。
- %%liver_NIH3D%%，一个采用软组织材料的肝脏网格。

`stls/cad__default.yaml` 中的每个条目都设置了网格文件、材料、颜色、缩放、位置和标识符。
%%system%% 值必须同时与 `cad.yaml` 中的 `gsystem` 名称以及包含 STL 文件的目录相匹配。这三个
器官的质心均位于 y 轴上（每个质心满足 `x = z = 0`），并沿 y 轴堆叠。肺部网格在建模时气管朝下，
因此通过绕 z 轴旋转 180° 的 `rotation` 将其转正。

另请参阅 [CAD 导入文档](/home/documentation/geometry/cad_imports) 以获取更多信息。

交互式查看器：

<iframe
  src="/home/assets/vtkjs-viewer.html?fileURL=/home/assets/images/examples/cad/cad.vtksz"
  title="Interactive VTK.js view of the CAD organ geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理列表

默认使用 `FTFP_BERT`，在 YAML 文件中通过 `phys_list: FTFP_BERT` 选择。

{% include notes/physics-list-note.md %}

<br/>

## 发生器

粒子的运动学参数在 YAML 文件中定义：

```yaml
gparticle:
  - name: gamma
    p: 380*keV
    delta_p: 120*keV
    multiplicity: 300
    theta: 90*deg
    delta_theta: 90*deg
    randomThetaModel: cosine
    phi: 180*deg
    delta_phi: 180*deg
    vx: 0*mm
    vy: -140*mm
    vz: 0*mm
    delta_vx: 20*mm
    delta_vy: 20*mm
    delta_vz: 20*mm
    randomVertexModel: sphere
```

此配置模拟了一个置于肝脏内的临床 **铱-192 HDR 近距离治疗放射源**：

- **能量** —— Ir-192 发射线状谱（主要谱线为 0.30–0.61 MeV）。这里用能量约为平均光子能量
  0.38 MeV 的光子来近似，并用 `delta_p` 展宽以覆盖该能谱。
- **位置** —— 顶点以肝脏在世界坐标中的质心 `(0, -140, 0) mm` 为中心，在半径约 35 mm 的球内
  均匀分布（`randomVertexModel: sphere` 以 `|delta_v|` 作为半径），以模拟放射源的驻留区域。
  器官沿 y 轴堆叠（`x = z = 0`），心脏位于原点，肝脏紧邻其下方，肺部位于上方。
- **方向** —— 在 4π 立体角内各向同性发射：θ 在 0–180° 范围内按 `cosine` 采样，
  φ 则在 0–360° 范围内均匀采样。

另请参阅 [内部发生器文档](/home/documentation/generator/internal) 以获取更多信息。

<br/>

## 数字化

每个器官在 `stls/cad__default.yaml` 中都被配置为 %%flux%% 灵敏探测器：

```yaml
defaults:
  digitization: flux

volumes:
  - name: heart_NIH3D
    identifier: "organ: 1"
```

%%flux%% 数字化采用**事例模式**探测器：每次击中写入一行输出，每行包含器官的
%%identifier%% 和沉积能量 %%totEdep%%。这使得单次运行即可分别统计三个器官的结果。

> 内置的 %%dosimeter%% 数字化也可以计算剂量，但它采用**运行模式**探测器，
> 会将灵敏探测器名称相同的所有击中累加到单条汇总记录中。
> 由于三个器官都共享同一个 `dosimeter` 名称，它们的结果会被合并为一个数值。
> 使用 %%flux%% 则可在每次击中的记录中保留器官标识。

### 吸收剂量

`plot_dose.py` 将每个器官的沉积能量求和，再除以器官质量，得到吸收剂量：

$$
D_{\text{organ}} = \frac{\sum_i \mathrm{totEdep}_i}{m_{\text{organ}}},
\qquad
m_{\text{organ}} = \rho \, V_{\text{mesh}}
$$

其中，求和遍历该器官的所有击中，\\(\rho\\) 是指定材料的密度
（`gemc cad.yaml -printSystemsMaterials` 报告血液、肺和软组织材料的密度分别为
1.06、1.04 和 1.03 g/cm³），\\(V_{\text{mesh}}\\) 是 CAD 网格体积
（原始有符号体积 × 均匀缩放因子 `scale`³）。1 戈瑞等于 1 焦耳每千克，
\\(1\,\mathrm{Gy} = 1\,\mathrm{J/kg}\\)。

### 照射时间

模拟发射固定数量的光子；对应的**实际照射时间**是活度为 \\(A\\) 的 Ir-192 放射源发射相同数量
光子所需的时间。设光子产额为 \\(Y\\)（每次衰变产生的光子数），则放射源每秒发射
\\(R = A\,Y\\) 个光子，因此对于 \\(N_\gamma = N_{\text{events}} \times m\\) 个模拟光子
（多重度为 \\(m\\)）：

$$
R = A \, Y,
\qquad
t_{\text{rad}} = \frac{N_\gamma}{A \, Y}
$$

`plot_dose.py` 默认采用标称活度为 \\(A = 10\ \mathrm{Ci} = 3.7\times10^{11}\\) Bq 的 HDR 源，
并设定每次 Ir-192 衰变产生 \\(Y = 2.3\\) 个光子（伽马谱线强度之和）；这两个参数可分别通过
`--activity` 和 `--yield` 调整。由于剂量和 \\(t_{\text{rad}}\\) 都与 \\(N_\gamma\\) 成正比，
单位治疗时间的吸收剂量（即剂量率）为 \\(D_{\text{organ}} / t_{\text{rad}}\\)，
按比例增加光子数（等效于延长驻留时间）即可达到所需的完整治疗剂量。

更多信息请参阅 [剂量计文档](/home/documentation/sensitivity/dosimeter)。

<br/>

## 用法

### 构建探测器

使用 Python 脚本 `cad.py` 上传 CAD 定义。该脚本读取 `stls/cad__default.yaml`，
并将配置存储到名为 `gemc.db` 的 SQLite 文件中。

```shell
./cad.py
```

{% include notes/python-api-note.md %}

另请参阅 [构建几何](/home/documentation/geometry/geometry_building) 以获取更多信息。

<br/>

### 运行 GEMC

文件 `cad.yaml` 可用于运行此配置。添加 `-gui` 以交互方式运行：

```shell
gemc cad.yaml -gui
```

根据需要修改 `cad.yaml`，例如添加粒子、控制线程数或更改输出。

<br/>

## 运行事例

{% include figure.html
src="/assets/images/examples/cad/gemc_view.png"
caption="CAD simulation: an Iridium-192 brachytherapy source inside the liver emits photons
isotropically, depositing dose in the imported liver, heart, and lung meshes."
%}

<br/>

## 输出

%%gstreamer%% 选项用于选择输出文件名和格式：

```yaml
gstreamer:
  - format: csv
    filename: organs
```

{% include notes/output-note.md %}

另请参阅 [输出文档](/home/documentation/output) 以获取更多信息。

<br/>

## 绘制各器官的剂量

先运行 GEMC，以便写出 flux CSV 数据流（增加事例数可改善危及器官的统计结果）：

```shell
gemc cad.yaml -n=200
```

然后用 `plot_dose.py` 绘制各器官的剂量。它读取 `organs_t0_digitized.csv`，
打印每个器官的沉积能量、质量和剂量，并绘制柱状图：

```shell
./plot_dose.py                       # nominal 10 Ci Ir-192 source
./plot_dose.py --activity 5          # a weaker 5 Ci source (rescales the irradiation time)
./plot_dose.py --save organs_dose.png
```

![CAD 各器官的剂量][cad-dose_per_organ]{:width="70%"}

放置放射源的肝脏吸收的剂量远高于其他器官；其正上方的心脏以及堆叠顶部的肺部接收的散射剂量则
小得多——这种剂量局限于局部的特性正是近距离放射治疗的优势所在。图表标题显示了模拟光子数所
对应的 Ir-192 照射时间（参见上文的[照射时间](#irradiation-time)）。

[cad-dose_per_organ]: /home/assets/images/examples/cad/dose_per_organ.png


## 使用 GEMC 分析器绘图

先运行 GEMC，模拟 200 个事例。默认的 YAML 文件会写出分析器所需的 CSV 数据流。

```shell
gemc cad.yaml -n=200
```

绘制每次击中的总沉积能量：

```shell
gemc-analyzer organs_t0_digitized.csv totEdep --kind csv
```

![CAD 每次击中的总沉积能量][cad-analyzer_totEdep]{:width="70%"}

[cad-analyzer_totEdep]: /home/assets/images/examples/cad/analyzer_totEdep.png
