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

从肝脏模型内部的放射源发出的辐射，有多少会到达心脏和肺部？

将三个解剖模型以 STL 网格的形式导入，并模拟由肝脏内部的铱-192 放射源发出的光子。%%flux%%
探测器记录每个器官中沉积的能量。脚本 `plot_dose.py` 将其转换为吸收剂量，并估算所模拟光子对应的照射时间。

这个简化模型用于教学和研究，以说明近距离放射治疗的原理。它并非临床治疗方案。

<br/>

## 快速上手

将示例复制到当前目录。要上传 CAD 定义、运行 200 个产生 CSV 输出的事件，并绘制每个器官的剂量：

```shell
gemc-example basic/cad
cd cad
./cad.py
gemc cad.yaml -n=200
./plot_dose.py
```

<br/>

## 几何

几何以声明方式定义在 `stls/cad__default.yaml` 中，并由 `cad.py` 上传到 `gemc.db`。

名为 %%stls%% 的 CAD 系统包含：

- %%heart_NIH3D%%，一个采用血液材料的心脏网格。
- %%respiratory_NIH3D%%，一个由 %%G4_LUNG_ICRP%% 制成的半透明肺部网格。
- %%liver_NIH3D%%，一个软组织肝脏网格。

`stls/cad__default.yaml` 中的每个条目都设置了网格文件、材料、颜色、缩放、位置和标识符。%%system%%
的取值必须同时与 `cad.yaml` 中的 `gsystem` 名称以及包含 STL 文件的目录相匹配。三个器官都以 y 轴为中心
（每个质心的 `x = z = 0`）并沿 y 轴堆叠，而肺部网格——其建模时气管朝下——带有绕 z 轴 180° 的 `rotation`，
将其翻转为正立方向。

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

## 物理过程列表

默认使用 `FTFP_BERT`，在 YAML 文件中通过 `phys_list: FTFP_BERT` 选择。

{% include notes/physics-list-note.md %}

<br/>

## 发生器

粒子运动学在 YAML 文件中定义：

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

这模拟了一个装入肝脏的临床 **铱-192 HDR 近距离放射治疗源**：

- **能量** —— Ir-192 发射线状能谱（主要谱线为 0.30–0.61 MeV）。此处用约 0.38 MeV 平均光子能量的光子加以近似，
  并通过 `delta_p` 展宽以覆盖整个能谱。
- **位置** —— 顶点为肝脏质心在世界坐标中的位置 `(0, -140, 0) mm`，在半径约 35 mm 的球体内均匀分布
  （`randomVertexModel: sphere` 使用 `|delta_v|` 作为半径），以模拟所装入的驻留区域。各器官沿 y 轴堆叠
  （`x = z = 0`），心脏位于原点，肝脏紧邻其下方，肺部位于其上方。
- **方向** —— 各向同性 4π 发射：对 θ 在 0–180° 范围内进行 `cosine` 采样，并结合 φ 在 0–360° 范围内的均匀分布。

另请参阅 [内部发生器文档](/home/documentation/generator/internal) 以获取更多信息。

<br/>

## 数字化

每个器官在 `stls/cad__default.yaml` 中都配置为一个 %%flux%% 灵敏探测器：

```yaml
defaults:
  digitization: flux

volumes:
  - name: heart_NIH3D
    identifier: "organ: 1"
```

%%flux%% 数字化是一种**事件模式**探测器：它为每次击中写入一行输出，每一行都携带器官 %%identifier%% 和沉积能量
%%totEdep%%。正是这一点使得单次运行就能分别解析出三个器官。

> 内置的 %%dosimeter%% 数字化同样可以计算剂量，但它是一种**运行模式**探测器，会将共享同一灵敏探测器名称的每次击中
> 累加到一条汇总记录中。由于三个器官共享同一个 `dosimeter` 名称，它们会被合并成一个数字。使用 %%flux%%
> 则能在每次击中上保留各器官的独立身份。

### 吸收剂量

`plot_dose.py` 对每个器官的沉积能量求和，并除以该器官的质量以获得吸收剂量：

$$
D_{\text{organ}} = \frac{\sum_i \mathrm{totEdep}_i}{m_{\text{organ}}},
\qquad
m_{\text{organ}} = \rho \, V_{\text{mesh}}
$$

其中求和遍历该器官的所有击中，\\(\rho\\) 是指定的材料密度（`gemc cad.yaml -printSystemsMaterials`
对血液、肺部和软组织材料分别报告 1.06、1.04 和 1.03 g/cm³），\\(V_{\text{mesh}}\\) 是 CAD 网格体积
（原生有符号体积 × 均匀 `scale` 的立方）。一戈瑞即每千克一焦耳，\\(1\,\mathrm{Gy} = 1\,\mathrm{J/kg}\\)。

### 照射时间

模拟发射固定数量的光子；对应的**真实照射时间**即活度为 \\(A\\) 的 Ir-192 源发射出这么多光子所需的时间。
在光子产额为 \\(Y\\)（每次衰变产生的光子数）时，放射源每秒发射 \\(R = A\,Y\\) 个光子，因此对于
\\(N_\gamma = N_{\text{events}} \times m\\) 个模拟光子（多重度 \\(m\\)）：

$$
R = A \, Y,
\qquad
t_{\text{rad}} = \frac{N_\gamma}{A \, Y}
$$

`plot_dose.py` 默认采用一个标称 HDR 源，\\(A = 10\ \mathrm{Ci} = 3.7\times10^{11}\\) Bq，以及
\\(Y = 2.3\\) 每次 Ir-192 衰变产生的光子数（各伽马谱线强度之和）；两者均可通过 `--activity` 和 `--yield`
调整。由于剂量和 \\(t_{\text{rad}}\\) 都随 \\(N_\gamma\\) 线性变化，单位治疗时间内的吸收剂量（剂量率）为
\\(D_{\text{organ}} / t_{\text{rad}}\\)，而完整的治疗剂量可通过增大光子数（等效地，增大驻留时间）来达到。

另请参阅 [剂量计文档](/home/documentation/sensitivity/dosimeter) 以获取更多信息。

<br/>

## 用法

### 构建探测器

使用 Python 脚本 `cad.py` 上传 CAD 定义。该脚本读取 `stls/cad__default.yaml` 并将设置存储到名为 `gemc.db`
的 SQLite 文件中。

```shell
./cad.py
```

{% include notes/python-api-note.md %}

另请参阅 [构建几何](/home/documentation/geometry/geometry_building) 以获取更多信息。

<br/>

### 运行 GEMC

可使用文件 `cad.yaml` 来运行该设置。添加 `-gui` 以交互方式运行：

```shell
gemc cad.yaml -gui
```

根据需要修改 `cad.yaml`，特别是添加粒子、控制线程数或更改输出。

<br/>

## 运行事件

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

## 绘制每个器官的剂量

先运行 GEMC，以便写入 flux CSV 数据流（事件越多，风险器官的统计就越好）：

```shell
gemc cad.yaml -n=200
```

然后用 `plot_dose.py` 绘制每个器官的剂量。它读取 `organs_t0_digitized.csv`，打印每个器官的沉积能量、质量和剂量，
并绘制柱状图：

```shell
./plot_dose.py                       # nominal 10 Ci Ir-192 source
./plot_dose.py --activity 5          # a weaker 5 Ci source (rescales the irradiation time)
./plot_dose.py --save organs_dose.png
```

![cad dose per organ][cad-dose_per_organ]{:width="70%"}

承载放射源的肝脏吸收的剂量远大于其他器官；紧邻其上方的心脏和位于堆叠顶部的肺部所受到的散射剂量则小得多——
正是这种局域化使得近距离放射治疗具有吸引力。标题报告了所模拟光子数所代表的 Ir-192 照射时间
（见上文 [照射时间](#irradiation-time)）。

[cad-dose_per_organ]: /home/assets/images/examples/cad/dose_per_organ.png


## 使用 GEMC Analyzer 绘图

先用 200 个事件运行 GEMC。默认的 YAML 文件会写入 analyzer CSV 数据流。

```shell
gemc cad.yaml -n=200
```

绘制每次击中沉积的总能量：

```shell
gemc-analyzer organs_t0_digitized.csv totEdep --kind csv
```

![cad total energy deposited per hit][cad-analyzer_totEdep]{:width="70%"}

[cad-analyzer_totEdep]: /home/assets/images/examples/cad/analyzer_totEdep.png

## 可尝试的内容

- 比较图中各器官的剂量。哪个器官包含放射源？
- 用不同的活度再次运行绘图脚本。变化的是所模拟光子的剂量，还是它们所代表的时间？
