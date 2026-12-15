---
layout: default
title: "Parabolic Mirror"
permalink: /examples/optical/parabolic_mirror.html
lang: zh
human_reviewed: false
---

# 抛物面反射镜示例
<hr style="height:4px;border:0;background:#4a90e2;">

本示例使用两个 Geant4 `G4Paraboloid` 实体构建了一个类似望远镜的光学反射镜。
一束平行的光学光子进入光学真空区域，
经反射镜壳体的内表面反射后，由标称焦点附近的一个小型
%%gPhotonDetector%% 面板收集。

<br/>

## 快速开始

将示例复制到当前目录，创建几何结构，并运行一个事例：

{% include notes/example-copy-note.md example="optical/parabolic_mirror" %}

```shell
gemc-example optical/parabolic_mirror
cd parabolic_mirror
./parabolic_mirror.py
gemc parabolic_mirror.yaml -n=1
```

<br/>

## 几何结构

反射镜是一个通过布尔运算构成的薄壳。几何脚本定义了两个用于构造壳体的
操作数：

* %%outer_dish%% - 外侧的 `G4Paraboloid`；
* %%inner_dish%% - 一个略小的 `G4Paraboloid`，用于定义空腔。

这两个操作数在发布时都将 %%exist%% 设为 %%0%%。它们不会作为探测器体放置，
但其实体仍可用于最终的布尔运算：

```python
mirror = GVolume("parabolic_dish")
mirror.mother = "optical_space"
mirror.solidsOpr = "outer_dish - inner_dish"
mirror.set_position(0, 0, mirror_z)
mirror.set_rotation(180, 0, 0)
mirror.material = "G4_Al"
mirror.mirror = "parabolic_reflector"
mirror.publish(cfg)
```

`G4Paraboloid` 要求 %%-dz%% 处的半径小于
%%+dz%% 处的半径。最终的壳体绕 x 轴旋转 180 度，使其开口一侧朝向
入射光子。

交互式查看器：

{% assign parabolic_mirror_vtk = "/assets/images/examples/parabolic_mirror/parabolic_mirror.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ parabolic_mirror_vtk }}"
  title="Interactive VTK.js view of the parabolic mirror geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/parabolic_mirror/gemc_view.png"
caption="Parabolic mirror simulation with 1 generated optical-photon event."
%}

<br/>

## 反射镜表面

反射镜镀层通过附着于最终布尔壳体的 `GMirror` 表皮表面（skin surface）定义：

```python
reflector = GMirror("parabolic_reflector")
reflector.type = "dielectric_metal"
reflector.finish = "polished"
reflector.model = "unified"
reflector.border = "SkinSurface"
reflector.photonEnergy = "2.0*eV 3.0*eV 4.0*eV 5.0*eV 6.0*eV"
reflector.reflectivity = "0.95 0.95 0.95 0.95 0.95"
reflector.publish(cfg)
```

```python
mirror.mirror = "parabolic_reflector"
```

有关反射镜表面的字段，
请参阅[反射镜文档](/home/documentation/optical/mirrors)。

<br/>

## 光子探测器

探测器放置在标称焦点附近，并使用 %%gPhotonDetector%%：

```python
detector = GVolume("focus_detector")
detector.make_tube(0, 60, 1, 0, 360)
detector.set_position(0, 0, focus_z)
detector.material = "opticalVacuum"
detector.digitization = "gPhotonDetector"
detector.set_identifier("panel", 1)
detector.publish(cfg)
```

运行控制卡启用光学物理过程，并将光学光子发射到
反射镜的入光口内：

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics

gparticle:
  - name: opticalphoton
    multiplicity: 200
    p: 3*eV
    vz: -42*cm
    delta_vx: 17*cm
    delta_vy: 17*cm
```

Geant4 可能会警告生成的光学光子的偏振矢量为零，并为其指定
随机偏振。对于这个简单的光源，出现该警告是预期行为。
