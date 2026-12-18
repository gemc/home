---
layout: default
title: "CLAS12 EC"
permalink: /examples/clas12/ec.html
lang: zh
human_reviewed: false
---

# CLAS12 电磁量能器示例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

铅吸收体和闪烁体条带在每个扇区中是如何排列的？

探索 `clas12-systems` 中的 CLAS12 电磁量能器（EC）几何结构。

{% assign example = site.data.examples | where: "title", "EC" | first %}

<br/>

## 快速上手

在 `clas12-systems` 仓库中，构建几何数据库并运行一次简短的模拟：

```shell
cd $GEMC_HOME/../clas12-systems/geometry_src/ec
./ec.py
gemc ec.yaml -n=1
```

<br/>

## 几何结构

下图所示的几何结构定义在 `geometry_src/ec/ec.py` 和 `geometry_src/ec/geometry.py` 中。
EC 构建器从本地 coatjava 几何工厂读取几何信息，将 CLAS12 量能器的扇区、盖板、铅吸收体和闪烁体条带
转换为 GEMC 体积，并将这些体积存储在 `gemc.db` 中。

世界体积（一个名为 %%root%% 的长方体）包含：

- 六个扇区母体积，名称从 %%ec_s1%% 到 %%ec_s6%%
- 每个扇区的盖板由三层组成（%%eclid1%% 到 %%eclid3%%）：两层不锈钢面板和一层 Last-a-Foam 芯材
- 铅吸收层，命名为 %%lead_<layer>_s<sector>_view_<view>_stack_<stack>%%
- U、V 和 W 闪烁体条带，分别命名为 %%U_strip_...%%、%%V_strip_...%% 和 %%W_strip_...%%

由于 EC 几何模型规模较大，本示例在 `_data/examples.yml` 中设置了 `pyvista-fast: true`，
以便在导出下方的交互式视图时使用 PyVista 的快速渲染路径。

交互式查看器：

{% assign ec_vtksz = "/home/assets/images/examples/ec/ec.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ ec_vtksz }}"
  title="Interactive VTK.js view of the CLAS12 EC geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理列表

默认使用 `FTFP_BERT`，在 YAML 文件中通过 `phys_list: FTFP_BERT` 指定。

{% include notes/physics-list-note.md %}

<br/>

## 粒子发生器

粒子的运动学参数在 YAML 文件中定义：

```yaml
gparticle:
  - name: e-
    p: 5000*MeV
    delta_p: 1*GeV
    theta: 25*deg
    delta_theta: 15*deg
    randomThetaModel: cosine
    phi: 60*deg
    delta_phi: 180*deg
```

更多信息请参阅[内部粒子发生器文档]( /home/documentation/generator/internal )。

<br/>

## 数字化

闪烁体条带使用 CLAS12 专用的 %%ec%% 数字化插件。标识符记录扇区编号、层编号和条带编号：

```python
gvolume.digitization = "ec"
gvolume.set_identifier("sector", sector, "layer", hipo_layer, "strip", strip)
```

<br/>

## 用法

### 构建探测器

使用 `geometry_src/ec/ec.py` 构建探测器。默认情况下，探测器配置存储在名为
`gemc.db` 的 SQLite 文件中。

更多信息请参阅[构建几何结构]( /home/documentation/geometry/geometry_building )。

<br/>

### 运行 GEMC

可以使用 `ec.yaml` 文件按此配置运行模拟。添加 `-gui` 即可交互式运行：

```shell
gemc ec.yaml -gui
```

可根据需要修改 `ec.yaml`，例如添加粒子、控制线程数或更改输出设置。

<br/>

## 运行事例

{% include figure.html
src="/assets/images/examples/ec/gemc_view.png"
caption="CLAS12 EC simulation: generated electrons showering in the electromagnetic calorimeter geometry."
%}

<br/>

## 输出

%%gstreamer%% 选项用于选择输出文件名和格式：

```yaml
gstreamer:
  - format: csv
    filename: ec
  - format: hipo
    filename: ec
```

更多信息请参阅[输出文档]( /home/documentation/output )。


## 使用 GEMC 分析器绘图

先运行 GEMC，模拟 2,000 个事例。使用默认的 YAML 配置时，GEMC 会写出供分析器使用的 CSV 数据流。

```shell
gemc ec.yaml -n=2000 -no_field=all -plugin_path=/opt/projects/gemc/clas12-systems/build
```

绘制每次击中的总沉积能量分布：

```shell
gemc-analyzer ec_t0_true_info.csv totalEDeposited --kind csv --data true_info
```

![EC 每次击中的总沉积能量分布][ec-analyzer_totEdep]{:width="70%"}

[ec-analyzer_totEdep]: /home/assets/images/examples/ec/analyzer_totEdep.png

绘制击中位置的二维分布图（横轴为 x，纵轴为 y）：

```shell
gemc-analyzer ec_t0_true_info.csv --kind csv --data true_info --plot yvsx --bins 80
```

![EC 击中位置的二维分布图（横轴为 x，纵轴为 y）][ec-analyzer_yvsx]{:width="70%"}

[ec-analyzer_yvsx]: /home/assets/images/examples/ec/analyzer_yvsx.png

## 动手尝试

- 从侧面观察一个扇区，辨认出交替排列的吸收层和闪烁体层。
- 比较两个相邻的扇区。它们的条带在扇区边缘处是如何对齐的？
