---
layout: default
title: "PyVista Geometry Visualization"
permalink: /examples/basic/pyvista.html
lang: ja
human_reviewed: false
---

# PyVista によるジオメトリの可視化
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

検出器の各コンポーネントは、意図したとおりに組み合わさっているでしょうか？

GEMC は [PyVista](https://docs.pyvista.org/) を使用して、検出器のジオメトリを Python から直接可視化します。
ジオメトリはインタラクティブに表示したり、Web 表示用に `.vtksz` ファイルとしてエクスポートしたり、
スクリーンショットとしてレンダリングしたりできます。完全な API リファレンスについては、
[PyVista API ドキュメント](/home/documentation/api/pyvista_api) を参照してください。

<br/>

## クイックスタート

サンプルを現在のディレクトリにコピーします。

```shell
gemc-example basic/pyvista
cd pyvista
./gemc_pyvista.py
```

ジオメトリをインタラクティブにプレビューするには、次のコマンドを実行します（PyVista のウィンドウが開きます）。

```shell
./gemc_pyvista.py -pv
```

<br/>

## ジオメトリ

このサンプルでは、`pyvista_basic_shapes.py` で 4 つのボリュームを定義しています。透明なコンテナボックス、
中実の円柱、球、およびコンテナ内に回転させて配置した小さなボックスです。

インタラクティブビューア：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/pyvista/pyvista.vtksz"
  title="Interactive VTK.js view of the pyvista geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 使い方

### ジオメトリの構築

```shell
./gemc_pyvista.py
```

{% include notes/python-api-note.md %}

<br/>

### GEMC の実行

```shell
gemc pyvista.yaml -n=10
```

インタラクティブに実行するには `-gui` を追加します。

## 試してみましょう

- プレビューを回転させ、各立体の位置を 2 方向から確認してみましょう。
- 外側のボリュームの不透明度を変更してみましょう。内部の部品が見えますか？
