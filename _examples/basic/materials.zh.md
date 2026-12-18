---
layout: default
title: "Materials"
permalink: /examples/basic/materials.html
lang: zh
human_reviewed: false
---

# 材料示例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

如何描述水、混合物或发光材料？

你可以使用 Geant4 内置材料，也可以按原子数或质量分数自定义材料。随后，还可以为材料添加光学
属性，以模拟闪烁光或切伦科夫光。

<br/>

{% assign example = site.data.examples | where: "title", "Materials" | first %}
你可以在浏览器中运行此示例：[![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

## 快速开始

将示例复制到当前目录。
执行以下命令创建几何模型并运行 10 个事例：

```shell
gemc-example basic/material
cd material
./materials.py
gemc materials.yaml -n=10
```

<br/>

## 几何模型

几何模型在 `materials.py` 中定义。

世界体（一个名为 %%root%% 的长方体）中包含沿 z 轴排列的五个形状和尺寸相同的圆管。
所有圆管的直径均为 10 cm，厚度均为 1 cm，从 z = 0 处开始排列，相邻圆管之间的间隙为 3 cm。
它们仅在颜色和材料定义上有所不同：

| 圆管 | 几何体名称 | 材料 | 定义方法 |
|------|-------------|----------|-------------------|
| 1 | %%tube_carbon%% | %%G4_C%% | Geant4 内置材料（石墨） |
| 2 | %%tube_water%% | %%custom_water%% | 分子组成（H2O） |
| 3 | %%tube_mixture%% | %%air_water_mixture%% | 质量分数（80% 空气，20% 水） |
| 4 | %%tube_scintillator%% | %%my_scintillator%% | 具有闪烁特性的类 NaI 材料 |
| 5 | %%tube_optical%% | %%optical_glass%% | 指定了折射率的 SiO2 |


交互式查看器：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/materials/material.vtksz"
  title="Interactive VTK.js view of the materials geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>


## 材料定义

### 圆管 1 — Geant4 内置材料

最简单的做法是直接将
[Geant4 材料数据库](https://geant4.web.cern.ch/documentation/dev/bfad_html/ForApplicationDevelopers/Appendix/materialNames.html)
中的材料名称赋给 `gvolume.material`：

```python
tube1.material = "G4_C"
```

无需创建 `GMaterial` 对象，GEMC 会在运行时解析该名称。

<br/>

### 圆管 2 — 分子组成

使用 `GMaterial` 和 `addNAtoms` 指定化学式中的原子种类及各自的数量：

```python
water = GMaterial("custom_water")
water.description = "Water defined by molecular composition (H2O)"
water.density = 1.0          # g/cm3
water.addNAtoms("H", 2)
water.addNAtoms("O", 1)
water.publish(cfg)
```

原子总数必须大于 1。

<br/>

### 圆管 3 — 质量分数

使用 `addMaterialWithFractionalMass` 按质量分数混合已有材料。
各组分的质量分数之和必须恰好等于 1：

```python
mixture = GMaterial("air_water_mixture")
mixture.description = "80% air / 20% water mixture"
mixture.density = 0.9601     # g/cm3
mixture.addMaterialWithFractionalMass("G4_AIR",   0.80)
mixture.addMaterialWithFractionalMass("G4_WATER", 0.20)
mixture.publish(cfg)
```

<br/>

### 圆管 4 — 闪烁特性

设置 `photonEnergy` 和闪烁相关字段，以启用光学光子发射。
所有随能量变化的物理量的取值个数都必须与 `photonEnergy` 的条目数相同：

```python
scintillator = GMaterial("my_scintillator")
scintillator.density = 3.67   # g/cm3
scintillator.addNAtoms("Na", 1)
scintillator.addNAtoms("I",  1)
scintillator.photonEnergy       = "2.0*eV 2.5*eV 3.0*eV 3.5*eV 4.0*eV"
scintillator.fastcomponent      = "1.0 0.9 0.8 0.7 0.6"
scintillator.slowcomponent      = "0.5 0.4 0.3 0.2 0.1"
scintillator.scintillationyield = 38000   # photons/MeV
scintillator.resolutionscale    = 1.0
scintillator.fasttimeconstant   = 6       # ns
scintillator.slowtimeconstant   = 88      # ns
scintillator.yieldratio         = 0.8
scintillator.birksConstant      = 0.00152
scintillator.publish(cfg)
```


<br/>

### 圆管 5 — 折射率（切伦科夫辐射）

设置 `photonEnergy` 和 `indexOfRefraction` 即可在材料中启用切伦科夫辐射，
还可以根据需要设置 `absorptionLength`。这与
[切伦科夫辐射示例](/home/examples/optical/cherenkov) 中采用的方法一致：

```python
optical_glass = GMaterial("optical_glass")
optical_glass.density = 2.5   # g/cm3
optical_glass.addNAtoms("Si", 1)
optical_glass.addNAtoms("O",  2)
optical_glass.photonEnergy      = "2.0*eV 3.0*eV 4.0*eV 5.0*eV"
optical_glass.indexOfRefraction = "1.458 1.466 1.476 1.490"
optical_glass.absorptionLength  = "3*m 3*m 3*m 3*m"
optical_glass.publish(cfg)
```

<br/>

## 物理列表

YAML 文件中选用了 `FTFP_BERT + G4OpticalPhysics`，以便跟踪闪烁和切伦科夫辐射产生的
光学光子。

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics
```

{% include notes/physics-list-note.md %}

<br/>

## 发生器

粒子的运动学参数在 YAML 文件中定义：

```yaml
gparticle:
  - name: proton
    p: 2000*MeV
    vz: -2*cm
    delta_vx: 0.1*cm
    delta_vy: 0.1*cm
    multiplicity: 1
```

更多信息请参阅[内置发生器文档]( /home/documentation/generator/internal )。

<br/>

## 使用方法

### 构建探测器

```shell
./materials.py
```

更多信息请参阅[构建几何模型]( /home/documentation/geometry/geometry_building )。

<br/>

### 运行 GEMC

```shell
gemc materials.yaml -n=10
```

场景标注和装饰元素保存在 `annotations.yaml` 中。单独运行主 YAML 文件可获得简洁的视图，
也可以同时传入两个 YAML 文件以显示标签和比例尺：

```shell
gemc materials.yaml -n=10
gemc materials.yaml annotations.yaml -n=10
```

添加 `-gui` 即可以交互方式运行。

<br/>

## 运行事例

{% include figure.html
src="/assets/images/examples/materials/gemc_view.png"
caption="Materials simulation: particles traversing the material samples."
%}

<br/>

## 输出

YAML 文件中配置了两个输出流：

```yaml
gstreamer:
  - format: csv
    filename: material
```

更多信息请参阅[输出文档]( /home/documentation/output )。

## 动手尝试

- 比较内置的水材料定义与使用氢和氧自定义的水材料定义。检查两者的密度。
- 改变混合物中各组分的质量分数，保持其总和等于 1。此时哪些组分占混合物总质量的
  大部分？
