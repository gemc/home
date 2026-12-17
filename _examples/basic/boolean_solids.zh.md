---
layout: default
title: "Boolean Solids"
permalink: /examples/basic/boolean_solids.html
lang: zh
human_reviewed: false
---

# 布尔实体示例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

如何在平板上切出一个孔，或用两个球体构造出一个透镜？

通过减法、并集和交集将较简单的形状组合起来，构建出平板、十字形和透镜。

<br/>

## 快速开始

将示例复制到当前目录。
创建几何并运行 10 个事例：

```shell
gemc-example basic/boolean_solids
cd boolean_solids
./boolean_solids.py
gemc boolean_solids.yaml -n=10
```

<br/>

## 几何

几何定义在 `boolean_solids.py` 中。

世界（一个名为 %%root%% 的盒子）包含三个可见的布尔体：

| 体 | 操作 | 组成部分 |
|--------|-----------|------------|
| %%plate_with_hole%% | 减法 | %%plate_box - plate_hole%% |
| %%cross%% | 并集 | %%bar + bar_rotated%% |
| %%lens%% | 交集 | %%sphere_one * sphere_two%% |

这些组成部分的体使用特殊材料 %%Component%%。它们定义了布尔表达式的操作数，但不会作为可见的探测器体放置。
生成的布尔体像其他任何 `GVolume` 一样放置，拥有自己的材料、颜色、位置和旋转。

交互式查看器：

{% assign boolean_solids_vtksz = "/assets/images/examples/boolean_solids/boolean_solids.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ boolean_solids_vtksz }}"
  title="Interactive VTK.js view of the boolean solids geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 布尔表达式

通过赋值 %%solidsOpr%% 来选择一个布尔实体：

```python
plate.solidsOpr = 'plate_box - plate_hole'
cross.solidsOpr = 'bar + bar_rotated'
lens.solidsOpr = 'sphere_one * sphere_two'
```

第一个操作数在其自身的原点处求值。第二个操作数使用相对于第一个操作数的自身位置和旋转。例如，
%%plate_hole%% 在从 %%plate_box%% 中减去之前会偏移 30 mm，因此孔是偏离中心的。

<br/>

## 发生器

粒子运动学定义在 YAML 文件中：

```yaml
gparticle:
  - name: e-
    p: 500*MeV
    theta: 90*deg
    vx: -40*cm
    delta_vx: 12*cm
    randomVertexModel: uniform
```

更多信息另请参阅[内部发生器文档]( /home/documentation/generator/internal )。

<br/>

## 用法

### 构建探测器

使用 Python 脚本 `boolean_solids.py` 构建探测器。默认情况下，该设置会存储在一个名为 `gemc.db` 的
SQLite 文件中。

```shell
./boolean_solids.py
```

更多信息另请参阅[构建几何]( /home/documentation/geometry/geometry_building )。

<br/>

### 运行 GEMC

可以使用文件 `boolean_solids.yaml` 来运行该设置。添加 `-gui` 以交互方式运行：

```shell
gemc boolean_solids.yaml -gui
```

<br/>

## 运行事例

{% include figure.html
src="/assets/images/examples/boolean_solids/gemc_view.png"
caption="Boolean solids simulation: electrons crossing the subtraction, union, and intersection volumes."
%}

## 可以尝试的内容

- 改变孔的半径，并从束流方向观察平板。
- 将两个球体的中心移得更近。它们的交集会如何变化？
