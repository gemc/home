---
layout: default
title: "Generator manipulations"
permalink: /examples/basic/generator_manipulations.html
lang: zh
human_reviewed: false
---

# 发生器操控
<hr style="height:4px;border:0;background:#4a90e2;">

如何将粒子散布到靶上，或改变它们的方向？

这些示例请使用 GEMC 0.5 或更高版本。
有关可执行程序和 Python 环境，请参阅[安装指南]({{ site.baseurl }}/installation/)。

十一张相互独立的操控卡分别隔离了顶点抖动、固定角度和角度采样。
每张卡都在同一个小管状靶内生成一个 1 GeV 的 geantino，以此代表一次靶事件。
下面的图表来自全新的模拟：
每张卡投掷 5,000 次，绘图前都会与生成粒子记录进行核对。每种情形还包含
它自己的 100 个事件的 GEMC 视图。

{% assign source = "https://github.com/gemc/src/tree/main/examples/basic/generator_manipulations" %}
{% assign source_files = source | replace: "/tree/", "/blob/" %}
{% assign cases = site.data.generator_cases %}

[浏览源示例]({{ source }})，其中包括几何、完整的 YAML 卡以及自动化检查。

## 快速上手

从你的 GEMC 安装中复制示例，并生成其 ASCII 几何：

```shell
gemc-example basic/generator_manipulations
cd generator_manipulations
python generator_manipulations.py -f ascii
gemc uniform_z.yaml -gui
```

使用 GUI 的 beam-on 控件生成事件，然后打开 Analyzer。XY 抖动卡会准备一张 2D
的 Y-对-X 图。Z 抖动和固定角度会准备三张直方图；其他卡则准备四张图。
所有卡都启用跨 beam-on 调用的累积。GUI Analyzer 需要 Qt Charts。
不带 %%-gui%% 运行任意一张卡，则会改为生成一份带种子的 5,000 事件 CSV 样本：

```shell
gemc uniform_z.yaml
```

每张卡都有自己的输出前缀。例如，%%uniform_z%% 会产生用于检查靶是否精确记录了所投掷顶点的
生成信息和真实信息 CSV 数据流。

## 几何与记录的物理量

真空世界中包含一个液氢管，以原点为中心，半径 25 mm，全长
40 mm，以 20% 的不透明度显示，以便透过它仍能看到轨迹。
它的 %%flux%% 灵敏度会记录源自其内部的粒子。抖动代表靶事件的产生
顶点。
Geantino 不会散射或产生次级粒子；%%recordZeroEdep: true%% 会保留它们的靶击中。
这对于这些配置来说，每个投掷粒子都给出一次击中。

{% include figure.html
src="/assets/images/examples/generator_manipulations/gemc_view.png"
alt="Geantinos originating at smeared vertices inside the transparent cylindrical target"
caption="The shared tube target with 100 events from the uniform-Z card, rendered by GEMC."
%}

{% assign vtk = "/assets/images/examples/generator_manipulations/generator_manipulations.vtksz" %}
<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ vtk }}"
  title="Interactive view of the tube target"
  width="100%" height="420" loading="lazy"
  style="border:1px solid #d0d7de;">
</iframe>

顶点图使用靶真实信息中的 %%vx%%、%%vy%% 和 %%vz%%，单位为 mm。这些是原始的
径迹顶点。而 %%avgx%%、%%avgy%% 和 %%avgz%% 字段描述的是靶内部的位置。
角度图使用保留的动量分量 %%px%%、%%py%% 和 %%pz%%，单位为 MeV/c。

网站图表使用 `pygemc` Analyzer 绘图函数，变量和布局由每张卡的 %%ganalysis%% 块
定义。它们是 GUI 中所示相同数据字段的离线图。网站的
Z 抖动图将 X 和 Y 放在一个横跨两列的 Z 直方图上方；固定角度图则使用
一行三张直方图。GUI 使用其单面板或四槽位布局。

## 顶点情形

抖动卡使用偏移后的中心 (2, -3, 0) mm，以表明随机偏移量是叠加到
标称位置上的。Z 抖动使用 theta = 90 度；XY 和球面抖动使用 theta = 45 度。
所有顶点抖动卡都使用 phi = 90 度。
均匀和高斯 XY 独立地变化两个横向坐标，并显示 2D 的 Y-对-X
分布图。独立的 uniform-Z 和 Gaussian-Z 卡则隔离纵向展宽。

- %%uniform%%：每个非零的 %%delta_vx%%、%%delta_vy%% 或 %%delta_vz%% 都是围绕其中心的半宽。
- %%gaussian%%：每个 delta 都是一个标准差。一维绘图窗口显示五个 sigma；
  这些显示范围不会截断生成。高斯 Z 使用 sigma = 3 mm，因此靶的半长
  包含了超过六个 sigma。高斯尾部是无界的；带种子的样本会检查其包含性。
- %%sphere%%：点在半径为
  %%sqrt(delta_vx^2 + delta_vy^2 + delta_vz^2)%% 的球内均匀分布。展宽 (1, 2, 2) mm 给出半径 3 mm，
  而非椭球的三个半轴。坐标投影为抛物线形，径向 CDF 为 %%(r/R)^3%%。

{% assign vertex_cases = cases | where: "group", "Vertices" %}
{% for case in vertex_cases %}
### {{ case.title }}

{{ case.expected }}

[完整的 {{ case.name }}.yaml]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>粒子设置</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.view_events }} events for {{ case.title }}.{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## 角度情形

角度卡将顶点固定在靶中心 (0, 0, 0) mm。%%randomThetaModel%% 支持 %%uniform%%、
%%gaussian%% 和 %%cosine%%。
对于 %%uniform%%，%%delta_theta%% 是半宽；对于 %%gaussian%%，它是标准差。
%%cosine%% 模型在 theta +/- delta_theta 范围内对 cos(theta) 均匀，给出正比于
sin(theta) 的密度，限制在 [0, 180] 度内。
theta 抖动卡使用 %%delta_theta: 20*deg%% 和标称 theta = 2 度。均匀采样跨越
[-18, 22] 度；高斯采样的均值为 2 度，sigma 为 20 度。负 theta 会反转
横向动量：重建的极角是非负的，方位角偏移 180 度。
余弦采样跨越 [0, 22] 度，因为其抽样被限制在物理极角范围内。
Phi 始终使用半宽为 %%delta_phi%% 的均匀采样；不存在 %%randomPhiModel%%。

对于动量 p，期望的分量为：

```text
px = p sin(theta) cos(phi)
py = p sin(theta) sin(phi)
pz = p cos(theta)
```

固定 theta 和 phi 卡将两个角度分别设置为 3 度和 45 度，且只显示这三张
动量直方图。均匀、高斯和余弦 theta 在其 2D 图中以 %%px%% 为纵轴、%%pz%% 为横轴显示。
余弦 theta 情形还给出一个平坦的
%%pz%% 分布。带有 phi 展宽的固定 theta 在 %%px%%/%%py%% 投影中描绘出一段弧。
环绕情形跨越 360 度，但动量没有不连续。
生成库中的角度以弧度存储；操控卡则使用显式的度数。

{% assign angular_cases = cases | where: "group", "Angles" %}
{% for case in angular_cases %}
### {{ case.title }}

{{ case.expected }}

[完整的 {{ case.name }}.yaml]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>粒子设置</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.view_events }} events for {{ case.title }}.{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## 验证与复现

在一个已配置的 GEMC 源代码树中，运行全部 11 项检查：

```shell
meson test -C build --suite generator_manipulations --print-errorlogs
```

这些检查要求每个顶点都在靶内，且每次投掷在靶上有一次击中。它们匹配事件 ID 和
顶点，比较动量分量，对 theta 和 phi 按 360 度取模进行重建，并测试期望的
概率分布。
XY 检查还会验证横向样本之间互不相关。这些测试会在临时目录中生成全新的几何和
输出，因此每种情形也可以独立运行。

要从网站仓库重新生成本页的图像和粒子设置：

```shell
python3 scripts/generate_example_assets.py generator_manipulations
```

网站的[资源指南]({{ site.baseurl }}/assets/assets.md)记录了所需的本地环境。
另请参阅[内部发生器指南]({{ site.baseurl }}/documentation/generator/internal)。

## 可尝试的内容

- 比较沿束流轴起始位置的均匀分布和高斯分布。
- 保持起始点固定，改变发射角度。比较由此得到的径迹。
