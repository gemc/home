---
layout: default
title: "Scintillator Barrel"
permalink: /examples/basic/scintillator_barrel.html
lang: zh
human_reviewed: false
---

# 闪烁体桶形探测器
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

本示例构建了一个圆柱形闪烁体桶形探测器，由 48 根梯形闪烁条排列成一个完整的圆环。
它演示了如何使用 `distribute_on_circle` API 沿圆周以相等的角度间隔复制几何体，
并展示了如何确定闪烁条的尺寸，使相邻表面几乎相接。


{% assign example = site.data.examples | where: "title", "Scintillator Barrel" | first %}
可以在浏览器中运行此示例：[![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## 快速上手

将示例复制到当前目录。
创建几何结构并运行 3 个事件：

{% include notes/example-copy-note.md example="basic/scintillator_barrel" %}

```shell
gemc-example basic/scintillator_barrel
cd scintillator_barrel
./scintillator_barrel.py
gemc scintillator_barrel.yaml
```

<br/>

## 几何结构

几何结构在 `scintillator_barrel.py` 中定义。世界体（一个名为 %%root%% 的长方体）包含
48 个排列成圆环的相同 %%paddle%% 几何体：

- 每个 %%paddle%% 都是一个 `G4Trap` 通用梯形体（%%G4_PLASTIC_SC_VINYLTOLUENE%%），其较宽的面
  沿径向朝外，较窄的面朝向束流轴。
- 闪烁条的尺寸采用弦长公式确定，使相邻的外侧表面相接：
  - 外侧半宽：`pX  = (radius + pY) × sin(π/n)`
  - 内侧半宽：`pLTX = (radius − pY) × sin(π/n)`
- `distribute_on_circle(n=48, radius=400 mm, align=True, axis='z')` 以相等的 7.5° 角度间隔
  绕 z 轴放置并旋转每个副本。

有关完整的 `distribute_on_circle` API 参考及尺寸计算的几何原理，请参阅
[结构辅助工具](/home/documentation/geometry/structure)文档。

交互式查看器（包含全部 48 根闪烁条的桶形探测器）：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/scintillator_barrel/scintillator_barrel.vtksz"
  title="Interactive VTK.js view of the scintillator_barrel geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理过程列表

默认使用 `QBBC`，在 YAML 文件中通过 `phys_list: QBBC` 选择。

{% include notes/physics-list-note.md %}

<br/>

## 粒子发生器

粒子的运动学参数在 YAML 文件中定义：

```yaml
gparticle:
  - name: proton
    p: 500*MeV
    theta: 90*deg
    delta_phi: 360*deg
    multiplicity: 3
```

更多信息另请参阅[内部粒子发生器文档]( /home/documentation/generator/internal )。

<br/>

## 数字化

每个 %%paddle%% 都采用 %%flux%% 数字化方式，并具有唯一的闪烁条标识符：

```python
paddle.digitization = "flux"
# ...
v.set_identifier("paddle", i)
```

更多信息请参阅 [Flux 文档]( /home/documentation/sensitivity/flux )。

<br/>

## `distribute_on_circle` API

`GVolume` 的 `distribute_on_circle` 方法沿半径为给定 `radius` 的圆周将模板几何体复制 `n` 次。
当 `align=True` 时，每个副本还会绕所选轴旋转其角位置 φᵢ 所对应的角度，
使每根闪烁条的局部坐标系保持径向对齐：

```python
for i, v in enumerate(paddle.distribute_on_circle(n, radius, align=True, axis='z')):
    v.set_identifier("paddle", i)
    v.publish(cfg)
```

该方法返回一个列表，其中包含彼此独立的 `GVolume` 副本，每个角度步长对应一个副本，各自命名为
`<name>_i`，并放置在 `(radius·cos φᵢ, radius·sin φᵢ, 0)` 处。
完整的 API 参考见[结构辅助工具](/home/documentation/geometry/structure)文档。

<br/>

## 用法

### 构建探测器

使用 Python 脚本 `scintillator_barrel.py` 构建探测器。默认情况下，探测器配置存储在名为
`gemc.db` 的 SQLite 文件中。可以通过命令行选项指定数据库类型、
变体和运行号。

更多信息另请参阅[构建几何结构]( /home/documentation/geometry/geometry_building )。

<br/>

### 运行 GEMC

使用文件 `scintillator_barrel.yaml` 运行仿真。添加 `-gui` 以交互方式运行：

```shell
gemc scintillator_barrel.yaml -gui
```

根据需要修改 `scintillator_barrel.yaml`，尤其是更改事件数量、
增加线程数或选择输出格式。

<br/>

## 运行事件

下图显示了一次事件后从端面观察到的桶形探测器，其中 3 个质子以 θ = 90° 沿径向
向外发射。每个质子穿过一根闪烁条。

{% include figure.html
src="/assets/images/examples/scintillator_barrel/gemc_view.png"
caption="Scintillator barrel viewed end-on along the beam axis. Three protons at θ = 90°
travel radially outward, each depositing energy in one paddle."
%}

<br/>

## 输出

%%gstreamer%% 选项用于选择输出文件名和格式：

```yaml
gstreamer:
  - format: csv
    filename: barrel
```

更多信息另请参阅[输出文档]( /home/documentation/output )。

<br/>

## 使用 GEMC Analyzer 绘图

首先运行 GEMC，模拟 1,000 个事件。默认的 YAML 文件会输出供分析器使用的 CSV 数据流。

```shell
gemc scintillator_barrel.yaml -n=1000
```

绘制每次击中的总沉积能量：

```shell
gemc-analyzer barrel_t0_digitized.csv totEdep --kind csv
```

![scintillator_barrel 每次击中的总沉积能量][scintillator_barrel-analyzer_totEdep]{:width="70%"}

[scintillator_barrel-analyzer_totEdep]: /home/assets/images/examples/scintillator_barrel/analyzer_totEdep.png

绘制真实粒子径迹的能量：

```shell
gemc-analyzer barrel_t0_true_info.csv E --kind csv --data true_info
```

![scintillator_barrel 真实粒子径迹的能量][scintillator_barrel-analyzer_true_energy]{:width="70%"}

[scintillator_barrel-analyzer_true_energy]: /home/assets/images/examples/scintillator_barrel/analyzer_true_energy.png
