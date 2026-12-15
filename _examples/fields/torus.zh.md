---
layout: default
title: "Torus ASCII Field Map"
permalink: /examples/fields/torus.html
lang: zh
human_reviewed: false
---

# 环面 ASCII 场图示例
<hr style="height:4px;border:0;background:#4a90e2;">

本示例展示了通过 `asciimap` 场插件加载的按方位角 phi 分段的 ASCII 场图。
示例使用透明的环面几何体，使场区域易于辨识。

{% assign example = site.data.examples | where: "title", "Torus ASCII Field Map" | first %}

<br/>

## 快速开始

将示例复制到当前目录，构建几何数据库，然后打开场显示：

{% include notes/example-copy-note.md example="fields/torus" %}

```shell
gemc-example fields/torus
cd torus
./torus.py
gemc torus.yaml -gui
```

<br/>

## 几何

几何在 `torus.py` 中定义。世界体 %%root%% 包含一个透明的环面几何体
%%torus_field_volume%%，其 %%mfield%% 属性设置为 %%torus%%。

<br/>

## 场定义

该 YAML 文件将 `torus_map.txt` 作为按方位角 phi 分段的 ASCII 场图加载：

```yaml
gfields:
  - name: torus
    type: asciimap
    symmetry: phi-segmented
    map: torus_map.txt
    field_unit: kilogauss
    interpolation: none
    integration_stepper: G4ClassicalRK4
    minimum_step: 1*mm
    coordinate1: "azimuthal,    4, 0*deg,  30*deg"
    coordinate2: "transverse,   6, 0*cm,   500*cm"
    coordinate3: "longitudinal, 6, 100*cm, 600*cm"
```

场图的前三列是 %%azimuthal%%、%%transverse%% 和 %%longitudinal%%。接下来的三列
是 %%Bx%%、%%By%% 和 %%Bz%%，单位为千高斯。

<br/>

## 场显示

{% include figure.html
src="/assets/images/examples/torus/gemc_view.png"
caption="Torus ASCII-map display: a transparent torus with field lines from a phi-segmented map."
%}

<br/>

## 用法

文件 `torus.yaml` 设置了 `n: 0`，因此该显示场景无需 `/run/beamOn`。添加
`-fieldAt` 可查看所配置的场在某一点处的值：

```shell
gemc torus.yaml -fieldAt="250*cm 0*cm 350*cm"
```
