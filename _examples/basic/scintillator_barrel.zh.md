---
layout: default
title: "Scintillator Barrel"
permalink: /examples/basic/scintillator_barrel.html
lang: zh
human_reviewed: false
---

# 桶形闪烁体探测器
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

如何在圆柱体周围排布闪烁体条，同时避免留下较大的间隙？

使用 `distribute_on_circle` 将 48 根梯形闪烁体条按等角间隔排列。计算各闪烁体条的宽度，
使相邻的侧面几乎贴合。


{% assign example = site.data.examples | where: "title", "Scintillator Barrel" | first %}
你可以在浏览器中运行本示例：[![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## 快速开始

将示例复制到当前目录。
执行以下命令创建几何模型并模拟 3 个事件：

```shell
gemc-example basic/scintillator_barrel
cd scintillator_barrel
./scintillator_barrel.py
gemc scintillator_barrel.yaml
```

<br/>

## 几何结构

几何结构在 `scintillator_barrel.py` 中定义。世界体（一个名为 %%root%% 的长方体）包含
48 个完全相同的 %%paddle%% 体，呈环形排列：

- 每个 %%paddle%% 都是一个 `G4Trap` 通用梯形体（%%G4_PLASTIC_SC_VINYLTOLUENE%%），
  较宽的面沿径向朝外，较窄的面朝向束流轴。
- 使用弦长公式确定闪烁体条的尺寸，使相邻闪烁体条的外表面彼此相接：
  - 外侧半宽：`pX  = (radius + pY) × sin(π/n)`
  - 内侧半宽：`pLTX = (radius − pY) × sin(π/n)`
- `distribute_on_circle(n=48, radius=400 mm, align=True, axis='z')` 以 7.5° 为角度步长，
  绕 z 轴依次放置并旋转各个副本。

有关 `distribute_on_circle` 的完整 API 参考及尺寸计算所依据的几何关系，请参阅
[结构辅助工具](/home/documentation/geometry/structure)文档。

交互式查看器（由 48 根闪烁体条组成的完整桶形探测器）：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/scintillator_barrel/scintillator_barrel.vtksz"
  title="Interactive VTK.js view of the scintillator_barrel geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理列表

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

更多信息另请参阅[内部发生器文档]( /home/documentation/generator/internal )。

<br/>

## 数字化

为每个 %%paddle%% 指定 %%flux%% 数字化方式，并分配唯一的闪烁体条标识符：

```python
paddle.digitization = "flux"
# ...
v.set_identifier("paddle", i)
```

更多信息请参阅 [Flux 文档]( /home/documentation/sensitivity/flux )。

<br/>

## `distribute_on_circle` API

`GVolume` 的 `distribute_on_circle` 方法沿半径为 `radius` 的圆周将模板体
复制 `n` 次。当 `align=True` 时，每个副本还会绕所选轴旋转其角位置所对应的角度 φᵢ，
使每根闪烁体条的局部坐标系保持径向对齐：

```python
for i, v in enumerate(paddle.distribute_on_circle(n, radius, align=True, axis='z')):
    v.set_identifier("paddle", i)
    v.publish(cfg)
```

该方法返回一个由相互独立的 `GVolume` 副本组成的列表，每个角度步长对应一个副本。各副本均命名为
`<name>_i`，位于 `(radius·cos φᵢ, radius·sin φᵢ, 0)`。
完整的 API 参考请参阅[结构辅助工具](/home/documentation/geometry/structure)文档。

<br/>

## 用法

### 构建探测器

使用 Python 脚本 `scintillator_barrel.py` 构建探测器。默认情况下，探测器配置
存储在名为 `gemc.db` 的 SQLite 文件中。可通过命令行选项指定数据库类型、
变体和运行编号。

更多信息另请参阅[构建几何模型]( /home/documentation/geometry/geometry_building )。

<br/>

### 运行 GEMC

使用 `scintillator_barrel.yaml` 文件运行模拟。添加 `-gui` 可进入交互模式：

```shell
gemc scintillator_barrel.yaml -gui
```

可根据需要修改 `scintillator_barrel.yaml`，例如更改事件数、
增加线程数或选择输出格式。

<br/>

## 模拟事件

下图展示了模拟一个事件后，沿束流轴观察桶形探测器的端视图。在该事件中，3 个质子以 θ = 90° 的极角
沿径向向外发射。每个质子都穿过一根闪烁体条。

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

## 使用 GEMC 分析器绘图

首先运行 GEMC，模拟 1,000 个事件。按照默认的 YAML 配置，GEMC 会输出供分析器使用的 CSV 数据流。

```shell
gemc scintillator_barrel.yaml -n=1000
```

绘制每次击中的总能量沉积：

```shell
gemc-analyzer barrel_t0_digitized.csv totEdep --kind csv
```

![scintillator_barrel 每次击中的总能量沉积][scintillator_barrel-analyzer_totEdep]{:width="70%"}

[scintillator_barrel-analyzer_totEdep]: /home/assets/images/examples/scintillator_barrel/analyzer_totEdep.png

绘制粒子径迹的真实能量：

```shell
gemc-analyzer barrel_t0_true_info.csv E --kind csv --data true_info
```

![scintillator_barrel 粒子径迹的真实能量][scintillator_barrel-analyzer_true_energy]{:width="70%"}

[scintillator_barrel-analyzer_true_energy]: /home/assets/images/examples/scintillator_barrel/analyzer_true_energy.png

## 动手尝试

- 更改闪烁体条的数量并重新计算其宽度。沿轴向观察环形结构。
- 保持闪烁体条的数量不变，增大半径。每根闪烁体条需要多宽？
