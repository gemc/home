---
layout: default
title: "CLAS12 EC"
permalink: /examples/clas12/ec.html
lang: ja
human_reviewed: false
---

# CLAS12 電磁カロリメータの例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

鉛吸収体とシンチレータストリップは、各セクターでどのように配置されているのでしょうか。

`clas12-systems` の CLAS12 電磁カロリメータ（EC）のジオメトリを見てみましょう。

{% assign example = site.data.examples | where: "title", "EC" | first %}

<br/>

## クイックスタート

`clas12-systems` リポジトリで、ジオメトリデータベースを構築し、短いシミュレーションを実行します。

```shell
cd $GEMC_HOME/../clas12-systems/geometry_src/ec
./ec.py
gemc ec.yaml -n=1
```

<br/>

## ジオメトリ

以下に示すジオメトリは、`geometry_src/ec/ec.py` と `geometry_src/ec/geometry.py` で定義されています。
EC ビルダーはローカルの coatjava ジオメトリファクトリを読み込み、CLAS12 カロリメータのセクター、蓋、
鉛吸収体、シンチレータストリップを GEMC のボリュームに変換し、`gemc.db` に格納します。

ワールド（%%root%% という名前のボックス）には以下が含まれます。

- %%ec_s1%% から %%ec_s6%% までの名前を持つ 6 つのセクターのマザーボリューム
- 各セクターの蓋を構成する 3 層（%%eclid1%% から %%eclid3%%）：2 枚のステンレス鋼製の表面材と Last-a-Foam 製の芯材
- %%lead_<layer>_s<sector>_view_<view>_stack_<stack>%% という名前の鉛吸収体層
- %%U_strip_...%%、%%V_strip_...%%、%%W_strip_...%% という名前の U、V、W シンチレータストリップ

EC のジオメトリは大規模なため、この例では以下のインタラクティブビューをエクスポートする際に
PyVista の高速レンダリング機能を使用するよう、`_data/examples.yml` で `pyvista-fast: true` を設定しています。

インタラクティブビューア：

{% assign ec_vtksz = "/home/assets/images/examples/ec/ec.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ ec_vtksz }}"
  title="Interactive VTK.js view of the CLAS12 EC geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理リスト

デフォルトでは `FTFP_BERT` が使用されます。YAML ファイルの `phys_list: FTFP_BERT` で指定されています。

{% include notes/physics-list-note.md %}

<br/>

## ジェネレータ

粒子の運動学的パラメータは YAML ファイルで定義されています。

```yaml
gparticle:
  - name: e-
    p: 5000*MeV
    delta_p: 1*GeV
    theta: 25*deg
    delta_theta: 15*deg
    randomThetaModel: cosine
    phi: 60*deg
    delta_phi: 180*deg
```

詳細については [内部ジェネレータのドキュメント]( /home/documentation/generator/internal ) も参照してください。

<br/>

## デジタイゼーション

シンチレータストリップには CLAS12 固有の %%ec%% デジタイゼーションプラグインを使用します。識別子にはセクター、
レイヤー、ストリップの各番号が記録されます。

```python
gvolume.digitization = "ec"
gvolume.set_identifier("sector", sector, "layer", hipo_layer, "strip", strip)
```

<br/>

## 使い方

### 検出器の構築

検出器の構築には `geometry_src/ec/ec.py` を使用します。デフォルトでは、検出器の構成は `gemc.db` という
名前の SQLite ファイルに格納されます。

詳細については [ジオメトリの構築]( /home/documentation/geometry/geometry_building ) も参照してください。

<br/>

### GEMC の実行

`ec.yaml` ファイルを使用して、この構成でシミュレーションを実行できます。対話モードで実行するには `-gui` を追加します。

```shell
gemc ec.yaml -gui
```

粒子の追加、スレッド数の調整、出力の変更など、必要に応じて `ec.yaml` を編集してください。

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/ec/gemc_view.png"
caption="CLAS12 EC simulation: generated electrons showering in the electromagnetic calorimeter geometry."
%}

<br/>

## 出力

%%gstreamer%% オプションで出力ファイル名と形式を指定します。

```yaml
gstreamer:
  - format: csv
    filename: ec
  - format: hipo
    filename: ec
```

詳細については [出力のドキュメント]( /home/documentation/output ) も参照してください。


## GEMC Analyzer によるプロット

まず、GEMC で 2,000 イベントをシミュレートします。デフォルトの YAML 設定では、GEMC Analyzer 用の CSV ストリームが出力されます。

```shell
gemc ec.yaml -n=2000 -no_field=all -plugin_path=/opt/projects/gemc/clas12-systems/build
```

ヒットごとに付与された総エネルギーをプロットします。

```shell
gemc-analyzer ec_t0_true_info.csv totalEDeposited --kind csv --data true_info
```

![EC のヒットごとの総付与エネルギー][ec-analyzer_totEdep]{:width="70%"}

[ec-analyzer_totEdep]: /home/assets/images/examples/ec/analyzer_totEdep.png

ヒット位置を横軸に x、縦軸に y をとってプロットします。

```shell
gemc-analyzer ec_t0_true_info.csv --kind csv --data true_info --plot yvsx --bins 80
```

![EC のヒット位置（横軸 x、縦軸 y）][ec-analyzer_yvsx]{:width="70%"}

[ec-analyzer_yvsx]: /home/assets/images/examples/ec/analyzer_yvsx.png

## 試してみること

- セクターを真横から見て、交互に並ぶ吸収体層とシンチレータ層を確認してみましょう。
- 隣り合う 2 つのセクターを比較してみましょう。両セクターの境界でストリップはどのように並んでいるでしょうか。
