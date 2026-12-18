---
layout: default
title: "PyVista Geometry Visualization"
permalink: /examples/basic/pyvista.html
lang: zh
human_reviewed: false
---

# PyVista 几何可视化
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

你的探测器各部件是否能按预期组装在一起？

GEMC 使用 [PyVista](https://docs.pyvista.org/) 直接在 Python 中实现探测器几何结构的可视化。
你可以交互式地查看几何结构，将其导出为 `.vtksz` 文件以便在网页中显示，
也可以将其渲染为截图。完整的 API 参考请参见 [PyVista API 文档](/home/documentation/api/pyvista_api)。

<br/>

## 快速上手

将示例复制到当前目录：

```shell
gemc-example basic/pyvista
cd pyvista
./gemc_pyvista.py
```

以交互方式预览几何结构（将打开一个 PyVista 窗口）：

```shell
./gemc_pyvista.py -pv
```

<br/>

## 几何结构

该示例在 `pyvista_basic_shapes.py` 中定义了四个几何体：一个透明的长方体容器、
一个实心圆柱体、一个球体，以及容器内一个经过旋转的小长方体。

交互式查看器：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/pyvista/pyvista.vtksz"
  title="Interactive VTK.js view of the pyvista geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 用法

### 构建几何结构

```shell
./gemc_pyvista.py
```

{% include notes/python-api-note.md %}

<br/>

### 运行 GEMC

```shell
gemc pyvista.yaml -n=10
```

添加 `-gui` 即可以交互方式运行。

## 动手试试

- 旋转预览视图，从两个方向检查各个几何体的位置。
- 更改外层几何体的不透明度。你能看到内部的部件吗？
