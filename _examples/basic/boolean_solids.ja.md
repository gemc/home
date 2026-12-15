---
layout: default
title: "Boolean Solids"
permalink: /examples/basic/boolean_solids.html
lang: ja
human_reviewed: false
---

# ブール演算ソリッドの例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

この例では、GEMC のソリッドに対するブール演算を示します。未配置のコンポーネントボリュームから、
穴をくり抜いたプレート、和集合で作成した十字形、2 つの球の共通部分で作成したレンズという
3 つのソリッドを構築して配置します。

<br/>

## クイックスタート

この例をカレントディレクトリにコピーします。
ジオメトリを作成して 10 イベントを実行するには、次のようにします。

{% include notes/example-copy-note.md example="basic/boolean_solids" %}

```shell
gemc-example basic/boolean_solids
cd boolean_solids
./boolean_solids.py
gemc boolean_solids.yaml -n=10
```

<br/>

## ジオメトリ

ジオメトリは `boolean_solids.py` で定義されています。

ワールド（%%root%% という名前のボックス）には、3 つの可視ブールボリュームが含まれています。

| ボリューム | 演算 | コンポーネント |
|--------|-----------|------------|
| %%plate_with_hole%% | 差集合 | %%plate_box - plate_hole%% |
| %%cross%% | 和集合 | %%bar + bar_rotated%% |
| %%lens%% | 共通部分 | %%sphere_one * sphere_two%% |

コンポーネントボリュームは特別な材料 %%Component%% を使用します。これらはブール式のオペランドを
定義しますが、可視の検出器ボリュームとしては配置されません。結果として得られるブールボリュームは、
他の `GVolume` と同様に、それぞれ固有の材料、色、位置、回転を指定して配置します。

インタラクティブビューア:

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

## ブール式

ブールソリッドは %%solidsOpr%% に式を設定することで指定します。

```python
plate.solidsOpr = 'plate_box - plate_hole'
cross.solidsOpr = 'bar + bar_rotated'
lens.solidsOpr = 'sphere_one * sphere_two'
```

最初のオペランドはそれ自身の原点で評価されます。2 番目のオペランドには、最初のオペランドに対する
相対的な位置と回転が適用されます。たとえば、%%plate_hole%% は 30 mm 移動してから
%%plate_box%% から差し引かれるため、穴は中心からずれた位置になります。

<br/>

## ジェネレータ

粒子の運動学的条件は YAML ファイルで定義されています。

```yaml
gparticle:
  - name: e-
    p: 500*MeV
    theta: 90*deg
    vx: -40*cm
    delta_vx: 12*cm
    randomVertexModel: uniform
```

詳細については、[内部ジェネレータのドキュメント]( /home/documentation/generator/internal ) も参照してください。

<br/>

## 使い方

### 検出器の構築

Python スクリプト `boolean_solids.py` を使用して検出器を構築します。デフォルトでは、構成は
`gemc.db` という名前の SQLite ファイルに保存されます。

```shell
./boolean_solids.py
```

詳細については、[ジオメトリの構築]( /home/documentation/geometry/geometry_building ) も参照してください。

<br/>

### GEMC の実行

`boolean_solids.yaml` ファイルを使用して、この構成で実行できます。インタラクティブに実行するには、
`-gui` を追加します。

```shell
gemc boolean_solids.yaml -gui
```

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/boolean_solids/gemc_view.png"
caption="Boolean solids simulation: electrons crossing the subtraction, union, and intersection volumes."
%}
