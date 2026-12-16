---
layout: default
permalink: /
lang: zh
human_reviewed: false
---

{% include gemc-logo.svg %}

<br/>

## 让 Geant4 模拟更易上手


**GEMC** 让用户能够更轻松地使用 [Geant4](https://geant4.web.cern.ch) 工具包研究
粒子和辐射与物质的相互作用。其框架旨在让用户以直观的方式处理复杂的实验装置。

用户用 Python 描述几何结构，指定要生成的粒子，
并选择要记录以供分析的物理量。  
随后，由编译后的 C++ 代码调用 Geant4 工具包执行模拟。

[在浏览器中试用示例](#try-gemc-in-your-browser) ·
[快速上手](/home/documentation/quickstart/) · [浏览示例](/home/examples/)


<br/>

## 工作原理

只需以下 10 行代码，即可测量边长为 5 厘米的立方体空气区域内的辐射剂量。

```python
detector = GVolume("AirDosimeter")
detector.mother = "root"
detector.description = "Dosimeter #22"
detector.make_box(2.5, 2.5, 2.5, "cm")  # Half the length of each side
detector.material = "G4_AIR"
detector.color = "FAFAD2"
detector.set_position(0, 0, 10, "mm")

detector.digitization = "dosimeter"
detector.set_identifier("dosimeter", 22)
detector.publish(cfg)
```


完成上述定义后，GEMC 会为你执行以下任务：


| GEMC 执行的任务                    | 在 Geant4 中的实现方式                                                                                   |
|-----------------------------------|--------------------------------------------------------------------------------------------------------|
| 构建并放置立方体                    | `DetectorConstruction::Construct()` 创建材料、几何实体、逻辑体和物理体。                                    |
| 定义灵敏探测器                      | `GSensitiveDetector` 继承自 `G4VSensitiveDetector`。                                                    |
| 将灵敏探测器关联到立方体             | `ConstructSDandField()` 将灵敏探测器指定给相应的逻辑体。                                                  |
| 记录能量沉积                        | `ProcessHits()` 更新派生自 `G4VHit` 的 `GHit` 对象。                                                    |
| 计算剂量                           | `Event` 和 `Run` 用户动作汇总所有线程的贡献。                                                            |
| 保存结果                           | 所选的输出插件写入探测器 ID、沉积能量和剂量。                                                             |
{: .zebra}


[查看基础示例 B1](/home/examples/basic/b1) ·
[查看剂量计输出](/home/documentation/sensitivity/dosimeter/)

<br/>


## 应用领域

- **辐射与医学。** 示例：[测量器官吸收的辐射剂量](/home/examples/basic/cad)
- **空间辐射与屏蔽。**
- **粒子探测器。** 示例：[简单通量探测器](/home/examples/basic/simple_flux)
- **光学。** 示例：[切伦科夫光](/home/examples/optical/cherenkov)
- **磁场。** 示例：[简单二极磁铁](/home/examples/fields/dipole)
- **教学。**

另见[示例](/home/examples)

<br/>

## 在浏览器中试用 GEMC

**无需安装。** 点击任一徽章即可打开 Jupyter 笔记本。运行模拟，更改
几何结构或束流，观察结果如何变化。

{% assign visible_examples = site.data.examples | where: "display", true %}

<table class="zebra compact-table">
  <tbody>
    {% for example in visible_examples %}
    <tr>
      <td>
        <a href="{{ example.binder }}" target="_blank" rel="noopener noreferrer">
          <img src="{{ example.badge }}" alt="{{ example.title }}">
        </a>
      </td>
      <td>{{ example.task | default: example.header }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>


<br/>

## 以三维视图探索模拟

旋转模型即可从不同角度查看，点击模型标题即可打开相应的示例。
CLAS12 模型展示了实际运行的粒子物理实验中使用的各个探测器。

{% assign gallery_examples = site.data.examples | where: "gallery", true %}

<div class="gallery-grid">
  {% for example in gallery_examples %}
    <article class="gallery-card">
      <h3 class="gallery-card-title">
        <a href="{{ example.link }}">
          {{ example.task | default: example.gallery_title | default: example.title }}
        </a>
      </h3>
      <iframe src="/home/assets/vtkjs-viewer.html?fileURL={{ example.vtksz }}"
        title="Interactive VTK.js view of {{ example.title }}"
        loading="lazy"></iframe>
      {% if example.header %}
        <p class="gallery-card-desc meta">{{ example.header }}</p>
      {% endif %}
    </article>
  {% endfor %}
</div>

<br/><br/>

## 编写代码、可视化几何结构、使用 Geant4 进行模拟、分析结果

下面的短片展示了[简单通量探测器](/home/examples/basic/simple_flux)示例中使用的代码。
运行代码时，`pyVista` 会即时显示几何结构。随后，GEMC 调用 Geant4 对该几何结构进行模拟，
并收集和分析命中（hit）数据。

另见[快速上手](/home/documentation/quickstart/)，了解如何设置甲烷气体靶并统计
穿过靶后方探测器的粒子数。

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

以下代码摘自实验装置的配置脚本，展示了如何在靶的下游放置一个很薄的计分平面。
每当粒子穿过该平面时，GEMC 就会记录一次 %%flux%% 命中。

```python
# Place a thin scoring plane downstream of the target.
flux_z = 50
flux_dx = 1
flux_dim = world_size * 0.8

# Define the plane as an air box inside the world volume.
gvolume = GVolume("FluxPlane")
gvolume.mother = "root"
gvolume.description = "Flux Scoring Plane"
gvolume.make_box(flux_dim * 0.5, flux_dim * 0.5, flux_dx * 0.5)
gvolume.material = "G4_AIR"
gvolume.color = "FAFAD2"
gvolume.set_position(0, 0, flux_z)

# Turn the volume into a GEMC flux detector and tag its output column.
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
gvolume.publish(cfg)
```

<br/><br/>

## GEMC 工作流程

只需描述一次实验装置，之后即可根据需要反复修改，无需重新编译任何代码。
GEMC 将几何结构和材料存储在独立于模拟引擎的 ASCII 或 SQLite 数据库中。
你可以在不同的束流条件下复用同一个模型，也可以只修改一个组件，保持其余部分不变。

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC 以 ASCII、CSV、JSON 或 ROOT 格式保存结果。使用 `gemc-analyzer` 可将 CSV 或 ROOT 文件中的数据绘制成图。

对于高级应用，你可以通过 C++ 插件扩展 GEMC，自定义探测器响应、电子学仿真、
磁场、粒子源和输出格式。

<br/><br/>

## 几何变体与运行（Run）

可以使用字符串（%%variation%%）或整数（%%run%%）标记同一基础几何结构的不同版本。
这些标记可用于在不同配置下运行 GEMC，或记录几何结构随时间的演变。
例如，在 CLAS12 中，我们使用 `rga_fall2018`、`rgm_summer2022` 等标记来选择实验配置，
使用 %%run%% 来选择相应的标定常数。

{% include figure.html
src="/assets/images/clas12v.gif"
alt="Two target positions inside the CLAS12 Central Detector"
caption="The target moves while the rest of the CLAS12 Central Detector stays in place."
%}

<br/><br/>

## 最新动态

<div class="news-feed news-feed--compact news-feed--homepage">
  {% assign shown_posts = 0 %}

{% for post in site.posts %}
{% assign show_post = false %}
{% if post.categories contains "news" %}
{% assign show_post = true %}
{% elsif post.categories contains "release" %}
{% assign show_post = true %}
{% elsif post.categories contains "roadmap" %}
{% assign show_post = true %}
{% endif %}

    {% if show_post %}
      {% include news-card.html post=post compact=true %}
      {% assign shown_posts = shown_posts | plus: 1 %}
    {% endif %}

    {% if shown_posts == 3 %}
      {% break %}
    {% endif %}

{% endfor %}
</div>

<p class="news-links">
  <a href="{{ "/news/" | relative_url }}">所有动态</a>
  ·
  <a href="{{ "/feed.xml" | relative_url }}">RSS 订阅</a>
</p>

<br/><br/>

## 引用 GEMC

如果你使用了 GEMC，请务必引用以下论文：

> M. Ungaro and the CLAS Collaboration, "The CLAS12 Geant4 simulation," *Nuclear Instruments and
> Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated
> Equipment* **959**, 163422 (2020). <https://doi.org/10.1016/j.nima.2020.163422>

BibTeX：

```bibtex
@article{UNGARO2020163422,
  title = {The CLAS12 Geant4 simulation},
  journal = {Nuclear Instruments and Methods in Physics Research Section A: Accelerators,
             Spectrometers, Detectors and Associated Equipment},
  volume = {959},
  pages = {163422},
  year = {2020},
  issn = {0168-9002},
  doi = {https://doi.org/10.1016/j.nima.2020.163422},
  url = {https://www.sciencedirect.com/science/article/pii/S0168900220300279},
  author = {M. Ungaro and {CLAS Collaboration}},
  keywords = {Geant4, GEMC, Simulation, Software, Database, Monte Carlo, CAD, STL, GDML, MYSQL, C++}
}
```

Bibitem：

```latex
\bibitem{UNGARO2020163422}
M. Ungaro and the CLAS Collaboration,
\newblock The CLAS12 Geant4 simulation.
\newblock Nuclear Instruments and Methods in Physics Research Section A \textbf{959}, 163422 (2020).
\newblock \doi{10.1016/j.nima.2020.163422}
```

<br/><br/>

## 源代码与许可证

[GEMC 源代码](https://github.com/gemc/src) 采用
[Apache 许可证 2.0 版](/home/license/) 授权。署名信息和第三方致谢见 [NOTICE](/home/license/#notice)。
该软件还依赖于若干采用独立许可证的第三方组件，
包括 Geant4、CLHEP、Qt、ROOT、SQLite 和 Assimp。

<br/><br/>

<hr/>

## Maurizio Ungaro 的个人寄语

在设计 CLAS12 探测器时，我有幸与一群杰出的物理学家共事。
他们每个人都精通复杂精密仪器的设计、原型制作、制造、测试和安装。
我还记得大家在会上用铅笔在纸上勾画构想的情景。后来，在最终建成的仪器上，我仍能辨认出当初的那些线条，不禁为之赞叹。

我希望他们能直接参与 Geant4 模拟，因为他们对几何结构和探测器响应有着第一手的了解。
我希望他们能够创建一个几何体，试着调整它的位置或换用另一种材料，
而不必先学习 Geant4 或 C++。

这就是我着手开发 GEMC 的原因。无论你从事哪个领域的工作，我都希望它能帮助你推进项目、解答疑问。

如果你在研究或教学中使用 GEMC，我很想听听你正在做些什么。
如果有任何地方不够清楚，或者你觉得有个示例会更有帮助，请[写信给我](mailto:{{ site.email }})。
你也可以[报告问题](https://github.com/gemc/src/issues)。
