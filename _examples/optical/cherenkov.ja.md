---
layout: default
title: "Cherenkov"
permalink: /examples/optical/cherenkov.html
lang: ja
human_reviewed: false
---

[low-img]: /home/assets/images/examples/cherenkov/low_index_radiator.png
[medium-img]: /home/assets/images/examples/cherenkov/medium_index_radiator.png
[high-img]: /home/assets/images/examples/cherenkov/high_index_radiator.png
[lowy-img]: /home/assets/images/examples/cherenkov/low_index_radiator_y_vs_x.png
[mediumy-img]: /home/assets/images/examples/cherenkov/medium_index_radiator_y_vs_x.png
[highy-img]: /home/assets/images/examples/cherenkov/high_index_radiator_y_vs_x.png


# チェレンコフ放射の例 
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

この例では、GEMC 検出器でチェレンコフ放射を有効にする方法を示します。
3 つのラジエーター名は、特定の実在材料を指さないデモ用のラベルです。これらの光学定数は非物理的な場合があり、
実在する材料の定義として解釈すべきではありません。

{% assign example = site.data.examples | where: "title", "Cherenkov" | first %}

この例はブラウザ上で実行できます: [![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## クイックスタート

この例を現在のディレクトリにコピーします。
ジオメトリを作成し、1 イベントを実行して ROOT および CSV の出力ファイルを生成するには、次のようにします:

{% include notes/example-copy-note.md example="optical/cherenkov" %}

```shell
gemc-example optical/cherenkov
cd cherenkov
./cherenkov.py
gemc cherenkov.yaml -n=1
```

<br/>

## ジオメトリ

下図に示すジオメトリは `cherenkov.py` で定義されています。次の 3 つのバリエーションで生成されます:
%%default%%、%%mediumIndexRadiator%%、%%highIndexRadiator%%。

ワールド（%%root%% という名前のボックス）には %%radiator%% ボックスが含まれます。ラジエーターの材料は、選択したバリエーションによって異なります:

{:.zebra .compact-table}

| バリエーション | 材料 | 色 | 屈折率の範囲 |
|-----------|----------|-------|------------------------|
| %%default%% | %%lowIndexRadiator%% | 赤 | 1.0010-1.0013 |
| %%mediumIndexRadiator%% | %%mediumIndexRadiator%% | 青 | 1.0110-1.0150 |
| %%highIndexRadiator%% | %%highIndexRadiator%% | 緑 | 1.0500-1.0530 |


- 4 つのボックス（%%detector_left%%、%%detector_right%%、%%detector_top%%、%%detector_bottom%%）で構成される %%gPhotonDetector%% 検出器。中央にはビームを通すための小さな穴が残されています。

インタラクティブビューア:

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/cherenkov/cherenkov.vtksz"
  title="Interactive VTK.js view of the Cherenkov geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/cherenkov/high_index_radiator.png"
caption="Cherenkov geometry with 1 generated electron. The highIndexRadiator volume (green, style = 2 renders it as a cloud) is the medium generating Cherenkov radiation."
%}


<br/>

## 物理リスト

YAML ファイルでは、デフォルトで `FTFP_BERT + G4OpticalPhysics` が使用されます。光学光子を生成するには、光学物理コンポーネントが必要です。

{% include notes/physics-list-note.md %}

<br/>

## ジェネレーター

粒子の運動学的条件は YAML ファイルで定義されます:

```yaml
gparticle:
  - name: e-
    p: 1000*MeV
    vz: -50*cm
```

詳細については [内部ジェネレーターのドキュメント]( /home/documentation/generator/internal ) も参照してください。


<br/>


## デジタイゼーション

検出器ボリュームの感度設定には、%%gPhotonDetector%% デジタイゼーション（GEMC に用意されている組み込みルーチンの 1 つ）を使用し、
`cherenkov.py` 内で指定します。

%%identifier%% は、異なる検出器ボックスを区別するために使用されます:

```python
backplate.digitization = "gPhotonDetector"
backplate.set_identifier("detector", panel_id)
```

詳細については [Flux のドキュメント]( /home/documentation/sensitivity/gPhotonDetector ) を参照してください。


<br/>

## 使い方

### 検出器のビルド

Python スクリプト `cherenkov.py` を使って検出器をビルドします。デフォルトでは、セットアップは
`gemc.db` という名前の SQLite ファイルに保存されます。コマンドラインオプションで、データベースの種類、バリエーション、ラン番号を指定できます。

詳細については [ジオメトリのビルド]( /home/documentation/geometry/geometry_building ) も参照してください。

<br/>

### GEMC の実行

セットアップの実行には `cherenkov.yaml` ファイルを使用できます。インタラクティブに実行するには `-gui` を追加します:

```shell
gemc cherenkov.yaml -gui
```

YAML では `g4view.cloudPoints: 60000` を設定し、ジオメトリのスクリーンショットでクラウド表示のボリュームを十分な点密度で描画できるようにしています。

必要に応じて `cherenkov.yaml` を変更して、粒子の追加、スレッド数の制御、出力の変更などを行ってください。
%%gPhotonDetector%% デジタイゼーションは、エネルギー付与がゼロの場合でも光学光子を記録するため、
この例では %%recordZeroEdep%% は必要ありません。

<br/>

### バリエーション

YAML ファイル内では、バリエーションは %%mediumIndexRadiator%% に設定されています。これを %%default%% または %%highIndexRadiator%%
に置き換えると、材料を変更できます。例:

```yaml
gsystem:
  - name: cherenkov
    variation: highIndexRadiator
```

ラジエーターの材料が異なると、下図に示すように光子の生成数と放出角も異なります。
これらの光学定数はデモ用の値であり、非物理的な場合があります。
バリエーションごとに個別の出力ファイルを作成したい場合は、%%gstreamer%% のファイル名にバリエーション名を使用してください。


<br/>

|:---:|:---:|:---:|
| ![低屈折率ラジエーター](/home/assets/images/examples/cherenkov/low_index_radiator.png) | ![中屈折率ラジエーター](/home/assets/images/examples/cherenkov/medium_index_radiator.png) | ![高屈折率ラジエーター](/home/assets/images/examples/cherenkov/high_index_radiator.png) |
| ![低屈折率ラジエーターの y 対 x](/home/assets/images/examples/cherenkov/low_index_radiator_y_vs_x.png) | ![中屈折率ラジエーターの y 対 x](/home/assets/images/examples/cherenkov/medium_index_radiator_y_vs_x.png) | ![高屈折率ラジエーターの y 対 x](/home/assets/images/examples/cherenkov/high_index_radiator_y_vs_x.png) |

<p class="image-caption">
  左: <span class="gstring">lowIndexRadiator</span>、中央: <span class="gstring">mediumIndexRadiator</span>、右: <span class="gstring">highIndexRadiator</span>。
</p>

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/cherenkov/gemc_view.png"
caption="Cherenkov simulation: electron beam entering the radiator volume."
%}

<br/>

## 出力

%%gstreamer%% オプションで出力ファイル名と形式を選択します:


```yaml
gstreamer:
  - format: csv
    filename: cherenkov
```

%%gPhotonDetector%% はイベント単位で処理を行うデジタイゼーションであるため、GEMC はスレッドごとに 1 つの出力ファイルを生成します。
ROOT ファイルの場合、`hadd` を使ってファイルをマージできます。

詳細については [出力のドキュメント]( /home/documentation/output ) も参照してください。

<br/>

## GEMC Analyzer によるプロット

まず GEMC を 1 イベントで実行します。デフォルトの YAML ファイルでは、解析ツール用の CSV ストリームが出力されます。

```shell
gemc cherenkov.yaml -n=1
```

ヒットごとに付与された総エネルギーをプロットします:

```shell
gemc-analyzer cherenkov_t0_digitized.csv totEdep --kind csv
```

![チェレンコフ放射のヒットごとの総エネルギー付与][cherenkov-analyzer_totEdep]{:width="70%"}

[cherenkov-analyzer_totEdep]: /home/assets/images/examples/cherenkov/analyzer_totEdep.png

ヒット位置の y 対 x をプロットします:

```shell
gemc-analyzer cherenkov_t0_true_info.csv --kind csv --data true_info --plot yvsx --bins 80
```

![チェレンコフ放射のヒット位置の y 対 x][cherenkov-analyzer_yvsx]{:width="70%"}

[cherenkov-analyzer_yvsx]: /home/assets/images/examples/cherenkov/analyzer_yvsx.png
