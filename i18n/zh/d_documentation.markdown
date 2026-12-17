---
layout: default
title: "文档"
permalink: /documentation/
lang: zh
human_reviewed: false
---

<!-- Upcoming with the next release -->

## 你想做什么？

- [运行首次模拟](/home/documentation/quickstart/)或[安装 GEMC](/home/installation/)
- [构建几何模型](/home/documentation/geometry/geoQuickstart)或
  [导入 CAD 模型](/home/documentation/geometry/cad_imports)
- [定义材料](/home/documentation/materials/materials)
- [选择粒子源](/home/documentation/generator/internal)
- [计算吸收剂量](/home/documentation/sensitivity/dosimeter/)
- [记录穿过某个表面的粒子](/home/documentation/sensitivity/flux)
- [查看粒子轨迹](/home/documentation/gui/gui_quickstart/)
- [保存模拟结果](/home/documentation/output/)
- [使用 Python 分析模拟结果](/home/documentation/api/analyzer)

GEMC 负责处理运行 Geant4 所涉及的编程细节。你仍需选择
[物理模型](/home/documentation/physics/physics)并决定如何验证模拟结果。
条件允许时，请将模拟结果与测量数据或你信赖的计算结果进行比较。

## 按主题分类的参考资料

{% include directory.html data=site.data.documentation columns=5 section_breaks=4 link_target="_self" %}
