---
layout: default
title: "Simple flux"
permalink: /examples/basic/simple_flux.html
lang: zh
human_reviewed: false
---

# 简易通量探测器
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

哪些粒子会穿过液氢靶后方的平面？

使用 %%flux%% 探测器记录这些粒子，并将它们的径迹与数字化击中进行比较。

{% assign example = site.data.examples | where: "title", "Simple Flux" | first %}

你可以在浏览器中运行此示例：[![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## 快速上手

将示例复制到当前目录。
运行以下命令，创建几何结构、模拟 10 个事例，并生成 ROOT 和 CSV 输出文件：

```shell
gemc-example basic/simple_flux
cd simple_flux
./simple_flux.py
gemc simple_flux.yaml -n=10
```

<br/>

## 几何结构

下图所示的几何结构在 `simple_flux.py` 中定义。

世界体（一个名为 %%root%% 的长方体）包含：

- %%target%%，一个圆柱形液氢靶（%%G4_lH2%%）
- %%FluxPlane%%，一个由空气（%%G4_AIR%%）构成的长方体，采用 %%flux%% 数字化例程


交互式查看器：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/simple_flux/simple_flux.vtksz"
  title="Interactive VTK.js view of the simple_flux geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>


<br/>

## 物理列表

默认使用 `QBBC`，在 YAML 文件中通过 `phys_list: QBBC` 选定。

{% include notes/physics-list-note.md %}

<br/>


## 粒子发生器

粒子的运动学参数在 YAML 文件中定义：

```yaml
gparticle:
  - name: proton
    p: 2000*MeV
    vz: -3*cm
    delta_vx: 0.1*cm
    delta_vy: 0.1*cm
    multiplicity: 10
```

更多信息另请参阅[内部发生器文档]( /home/documentation/generator/internal )。

<br/>


## 数字化

在 `simple_flux.py` 中，通过 %%flux%% 数字化例程（GEMC 预置例程之一）指定 %%FluxPlane%% 的灵敏响应，
其标识符为 %%flux_plane = 1%%。

```python
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
```

在本例中，%%identifier%% 包含一个名称：%%flux_plane%%。

更多信息请参阅[通量文档]( /home/documentation/sensitivity/flux )。


除数字化变量外，模拟真值信息也会保存到输出流中。

{% include notes/true_info-note.md %}


<br/>

## 用法

### 构建探测器

使用 Python 脚本 `simple_flux.py` 构建探测器。默认情况下，探测器配置存储在名为 `gemc.db` 的 SQLite 文件中。
可通过命令行选项指定数据库类型、配置变体和运行编号。

更多信息另请参阅[构建几何结构]( /home/documentation/geometry/geometry_building )。


<br/>

### 运行 GEMC

可以使用 `simple_flux.yaml` 文件按此配置运行模拟。添加 `-gui` 选项可进行交互式运行：

```shell
gemc simple_flux.yaml -gui
```

可根据需要修改 `simple_flux.yaml`，例如添加粒子、控制线程数或更改输出。

<br/>

## 模拟事例

{% include figure.html
src="/assets/images/examples/simple_flux/gemc_view.png"
caption="Simple flux simulation: proton tracks traversing the flux detector volumes."
%}

<br/>

## 输出

%%gstreamer%% 选项用于选择输出文件名和格式：

```yaml
gstreamer:
  - format: csv
    filename: simple_flux
```

由于 %%flux%% 按事例进行数字化处理，GEMC 将为每个线程生成一个输出文件。
对于 ROOT 文件，可以使用 `hadd` 将其合并。


更多信息另请参阅[输出文档]( /home/documentation/output )。


<br/>

## 使用 GEMC 分析器绘图

首先运行 GEMC，模拟 10,000 个事例。按照默认的 YAML 配置，GEMC 会输出供分析器使用的 CSV 数据流。

```shell
gemc simple_flux.yaml -n=10000
```

绘制每次击中沉积的总能量：

```shell
gemc-analyzer simple_flux_t0_digitized.csv totEdep --kind csv
```

![simple_flux 每次击中沉积的总能量][simple_flux-analyzer_totEdep]{:width="70%"}

[simple_flux-analyzer_totEdep]: /home/assets/images/examples/simple_flux/analyzer_totEdep.png

绘制粒子径迹的能量真值：

```shell
gemc-analyzer simple_flux_t0_true_info.csv E --kind csv --data true_info
```

![simple_flux 粒子径迹的能量真值][simple_flux-analyzer_true_energy]{:width="70%"}

[simple_flux-analyzer_true_energy]: /home/assets/images/examples/simple_flux/analyzer_true_energy.png

## 可以尝试的操作

- 在世界体内将该平面移到离靶更远的位置。比较同一束流条件下粒子穿过平面的
  次数。
- 比较在两个位置记录到的粒子类型。
