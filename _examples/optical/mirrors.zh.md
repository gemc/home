---
layout: default
title: "Mirrors"
permalink: /examples/optical/mirrors.html
lang: zh
human_reviewed: false
---

# 反射镜示例
<hr style="height:4px;border:0;background:#4a90e2;">

本示例展示 GEMC 的光学表面（“反射镜”）。三个完全相同的 1 GeV 电子穿过一个低折射率气体辐射体，
每个电子都瞄准一块反射板的中心。切伦科夫光子保持在各电子前进方向周围的狭窄锥形区域内，
并落到该电子对应的反射板上。每块反射板演示一种不同的反射镜定义：

* %%polished_metal%% - `dielectric_metal` / `polished` / `unified` 表皮表面（skin surface），带有
  显式的反射率表：典型的金属镀膜反射镜；
* %%rough_metal%% - 相同的表皮表面，但采用 `ground` 磨砂表面处理：反射光分布在镜面反射瓣内
  （%%specularlobe%% = 1），其模糊程度由 %%sigmaAlpha%% 设定；
* %%semi_transparent%% - 一面半镀银反射镜，定义为辐射体与其反射板之间的**边界表面**：
  60% 的光子被反射，30% 的光子透过
  反射板（%%transmittance%%），10% 被吸收。

每块反射板都将其光子反射回各自上游的光子探测器面板（使用
%%gPhotonDetector%% 数字化处理，并以对应反射镜的颜色绘制），因此各面板所处的条件相同，
只有反射方式不同。第四块面板统计透射光子的数量，
这些光子在到达面板前会穿过半透明板后方的一段大间隙。典型的相对光子计数
（平面面板 = 1）：

| 面板 | 表面 | 相对计数 |
|---|---|---|
| 平面（金色） | 抛光，R = 0.90 | 1.00 |
| 粗糙（番茄红） | 镜面反射瓣，sigmaAlpha = 0.03 | 约 0.99（图像模糊，少量光子漏出） |
| 半透明（蓝色） | 反射，R = 0.60 | 约 0.69（= 0.60 / 0.90） |
| 后方（蓝色） | 透射，T = 0.30 | 约 0.37（= 0.30 / 0.90） |

<br/>

## 快速开始

将示例复制到当前目录。
要创建几何结构、运行 10 个事件并生成 CSV 输出文件，请执行：

{% include notes/example-copy-note.md example="optical/mirrors" %}

```shell
gemc-example optical/mirrors
cd mirrors
./mirrors.py
gemc mirrors.yaml -n=10
```

<br/>

## 几何结构

几何结构在 `mirrors.py` 中定义。世界体 %%root%% 包含一个体积为 1 m^3 的气体辐射体
（%%radiatorGas%%，一种折射率约为 1.001 的演示用气体）。辐射体内部包含：

* 辐射体中部的三块薄板：两块设置了表皮反射镜的铝板，以及
  %%semi_transparent%% 边界表面所对应的半透明板；该半透明板由辐射体气体制成，
  使透射光子能够不受干扰地继续传播；
* 三块上游光子探测器面板，每块都与一块反射板对齐，并以对应反射镜的
  颜色绘制，用于收集该反射板反射的光子；
* 半透明板后方的一段长透射间隙，填充光学真空
  （折射率为 1），使电子在间隙内不产生切伦科夫辐射，
  并使透射光子穿过间隙的过程清晰可见；
* 间隙末端的第四块面板，用于收集透射光子。

交互式查看器：

{% assign mirrors_vtk = "/assets/images/examples/mirrors/mirrors.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ mirrors_vtk }}"
  title="Interactive VTK.js view of the mirrors geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/mirrors/gemc_view.png"
caption="Mirrors simulation with 1 generated event."
%}

<br/>

## 反射镜定义

每面反射镜都是一个与几何结构一同发布的 `GMirror`：

```python
polished = GMirror("polished_metal")
polished.type = "dielectric_metal"
polished.finish = "polished"
polished.model = "unified"
polished.border = "SkinSurface"
polished.photonEnergy = "2.0*eV 3.0*eV 4.0*eV 5.0*eV 6.0*eV"
polished.reflectivity = "0.90 0.90 0.89 0.88 0.87"
polished.publish(cfg)
```

几何体通过名称引用这些反射镜：

```python
plate.mirror = "polished_metal"
```

完整的字段参考
请参阅[反射镜文档](/home/documentation/optical/mirrors)。

<br/>

## 物理

控制卡启用光学物理：

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics
```

运行该示例会打印出 GEMC 创建的表面：

```text
G4World: created optical surface <mirrors/polished_metal> type <dielectric_metal>,
finish <polished>, model <unified>
G4World: created 3 optical surfaces, attached to 2 skin and 1 border logical surfaces
```


## 使用 GEMC 分析器绘图

请先运行 GEMC，模拟 10 个事件。默认的 YAML 文件会将分析器的数据流写入 CSV 文件。

```shell
gemc mirrors.yaml -n=10
```

### 各面板的 y 对 x 分布

下图按 %%panel%% 分别显示光学光子的击中位置。后方透射面板
单独绘图，不与半透明反射面板的图合并。每张图上
显示的计数是从真值信息流中选出的行数。

| | |
|:---:|:---:|
| ![平面面板 y 对 x 分布][mirrors-flat-panel-yvsx] | ![粗糙面板 y 对 x 分布][mirrors-rough-panel-yvsx] |
| 平面反射面板<br>计数 = 2,445 | 粗糙反射面板<br>计数 = 2,269 |
| ![半透明面板 y 对 x 分布][mirrors-semi-panel-yvsx] | ![后方面板 y 对 x 分布][mirrors-back-panel-yvsx] |
| 半透明反射面板<br>计数 = 1,681 | 后方透射面板<br>计数 = 918 |

[mirrors-flat-panel-yvsx]: /home/assets/images/examples/mirrors/flat_panel_y_vs_x.png
[mirrors-rough-panel-yvsx]: /home/assets/images/examples/mirrors/rough_panel_y_vs_x.png
[mirrors-semi-panel-yvsx]: /home/assets/images/examples/mirrors/semi_panel_y_vs_x.png
[mirrors-back-panel-yvsx]: /home/assets/images/examples/mirrors/back_panel_y_vs_x.png
