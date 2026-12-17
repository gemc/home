---
layout: default
title: "Boolean Solids"
permalink: /examples/basic/boolean_solids.html
lang: ja
human_reviewed: false
---

# ブーリアンソリッドの例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

プレートに穴を開けたり、2つの球からレンズを形作ったりするには、どうすればよいでしょうか？

より単純な形状を減算・和・積によって組み合わせ、プレート、十字、レンズを作り上げます。

<br/>

## クイックスタート

この例を現在のディレクトリにコピーします。
ジオメトリを作成して10イベントを実行するには、次のようにします。

```shell
gemc-example basic/boolean_solids
cd boolean_solids
./boolean_solids.py
gemc boolean_solids.yaml -n=10
```

<br/>

## ジオメトリ

ジオメトリは `boolean_solids.py` で定義されています。

ワールド（%%root%% という名前のボックス）には、3つの可視ブーリアンボリュームが含まれています。

| ボリューム | 操作 | 構成要素 |
|--------|-----------|------------|
| %%plate_with_hole%% | 減算 | %%plate_box - plate_hole%% |
| %%cross%% | 和 | %%bar + bar_rotated%% |
| %%lens%% | 積 | %%sphere_one * sphere_two%% |

構成要素のボリュームには特別な材料 %%Component%% が使われています。これらはブーリアン式の
被演算子を定義しますが、可視の検出器ボリュームとしては配置されません。結果として得られる
ブーリアンボリュームは、他の `GVolume` と同様に、独自の材料、色、位置、回転を持って配置されます。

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

## ブーリアン式

ブーリアンソリッドは %%solidsOpr%% を割り当てることで選択されます。

```python
plate.solidsOpr = 'plate_box - plate_hole'
cross.solidsOpr = 'bar + bar_rotated'
lens.solidsOpr = 'sphere_one * sphere_two'
```

最初の被演算子は、それ自身の原点で評価されます。2番目の被演算子は、最初の被演算子に対する
それ自身の位置と回転を使用します。たとえば、%%plate_hole%% は %%plate_box%% から減算される前に
30 mm ずらされるため、穴は中心からずれた位置になります。

<br/>

## ジェネレータ

粒子の運動学はYAMLファイルで定義されています。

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

### 検出器のビルド

Python スクリプト `boolean_solids.py` を使って検出器をビルドします。デフォルトでは、セットアップは
`gemc.db` という名前の SQLite ファイルに保存されます。

```shell
./boolean_solids.py
```

詳細については、[ジオメトリのビルド]( /home/documentation/geometry/geometry_building ) も参照してください。

<br/>

### GEMC の実行

`boolean_solids.yaml` ファイルを使ってセットアップを実行できます。インタラクティブに実行するには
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

## 試してみよう

- 穴の半径を変更し、ビームの方向からプレートを観察してみましょう。
- 2つの球の中心を近づけてみましょう。それらの積はどのように変化するでしょうか？
