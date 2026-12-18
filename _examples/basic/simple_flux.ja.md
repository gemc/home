---
layout: default
title: "Simple flux"
permalink: /examples/basic/simple_flux.html
lang: ja
human_reviewed: false
---

# シンプルなフラックス検出器
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

液体水素ターゲットの下流にある平面を、どのような粒子が通過するのでしょうか。

%%flux%% 検出器を使って粒子を記録し、その飛跡をデジタル化されたヒットと比較します。

{% assign example = site.data.examples | where: "title", "Simple Flux" | first %}

この例はブラウザ上で実行できます。 [![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## クイックスタート

この例を現在のディレクトリにコピーします。
ジオメトリを作成し、10 イベントを実行して、ROOT および CSV 形式の出力ファイルを生成するには、次のコマンドを実行します。

```shell
gemc-example basic/simple_flux
cd simple_flux
./simple_flux.py
gemc simple_flux.yaml -n=10
```

<br/>

## ジオメトリ

以下に示すジオメトリは `simple_flux.py` で定義されています。

ワールド（%%root%% という名前のボックス）には、次のボリュームが含まれます。

- %%target%%：円柱状の液体水素ターゲット（%%G4_lH2%%）
- %%FluxPlane%%：空気（%%G4_AIR%%）で構成され、デジタル化ルーチン %%flux%% が割り当てられたボックス


インタラクティブビューア：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/simple_flux/simple_flux.vtksz"
  title="Interactive VTK.js view of the simple_flux geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>


<br/>

## 物理リスト

デフォルトでは `QBBC` が使用されます。YAML ファイルで `phys_list: QBBC` と指定して選択します。

{% include notes/physics-list-note.md %}

<br/>


## ジェネレータ

粒子の運動学的パラメータは YAML ファイルで次のように定義されています。

```yaml
gparticle:
  - name: proton
    p: 2000*MeV
    vz: -3*cm
    delta_vx: 0.1*cm
    delta_vy: 0.1*cm
    multiplicity: 10
```

詳細については、[内部ジェネレータのドキュメント]( /home/documentation/generator/internal ) も参照してください。

<br/>


## デジタル化

`simple_flux.py` では、%%FluxPlane%% の感度を GEMC 組み込みのデジタル化ルーチンの 1 つである %%flux%% で指定し、
識別子を %%flux_plane = 1%% に設定しています。

```python
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
```

この場合、%%identifier%% に含まれる名前は %%flux_plane%% の 1 つです。

詳細については、[フラックスのドキュメント]( /home/documentation/sensitivity/flux ) を参照してください。


デジタル化された変数に加えて、シミュレーションの真値情報も出力ストリームに保存されます。

{% include notes/true_info-note.md %}


<br/>

## 使い方

### 検出器の構築

Python スクリプト `simple_flux.py` を使って検出器を構築します。デフォルトでは、検出器の構成は `gemc.db` という名前の
SQLite ファイルに保存されます。コマンドラインオプションでデータベースの種類、バリエーション、ラン番号を指定できます。

詳細については、[ジオメトリの構築]( /home/documentation/geometry/geometry_building ) も参照してください。


<br/>

### GEMC の実行

`simple_flux.yaml` ファイルを使って、この構成でシミュレーションを実行できます。対話形式で実行するには `-gui` を追加します。

```shell
gemc simple_flux.yaml -gui
```

必要に応じて `simple_flux.yaml` を変更し、粒子の追加、スレッド数の調整、出力の変更などを行います。

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/simple_flux/gemc_view.png"
caption="Simple flux simulation: proton tracks traversing the flux detector volumes."
%}

<br/>

## 出力

%%gstreamer%% オプションで出力ファイル名と出力形式を選択します。

```yaml
gstreamer:
  - format: csv
    filename: simple_flux
```

%%flux%% ではイベントごとにデジタル化を行うため、GEMC はスレッドごとに 1 つの出力ファイルを生成します。
ROOT ファイルの場合は、`hadd` を使ってファイルをマージできます。


詳細については、[出力のドキュメント]( /home/documentation/output ) も参照してください。


<br/>

## GEMC アナライザによるプロット

まず、GEMC で 10,000 イベントを実行します。デフォルトの YAML ファイルの設定では、アナライザ用の CSV ストリームが出力されます。

```shell
gemc simple_flux.yaml -n=10000
```

ヒットごとの総付与エネルギーをプロットします。

```shell
gemc-analyzer simple_flux_t0_digitized.csv totEdep --kind csv
```

![simple_flux のヒットごとの総付与エネルギー][simple_flux-analyzer_totEdep]{:width="70%"}

[simple_flux-analyzer_totEdep]: /home/assets/images/examples/simple_flux/analyzer_totEdep.png

粒子の飛跡に沿ったエネルギーの真値をプロットします。

```shell
gemc-analyzer simple_flux_t0_true_info.csv E --kind csv --data true_info
```

![simple_flux の粒子の飛跡に沿ったエネルギーの真値][simple_flux-analyzer_true_energy]{:width="70%"}

[simple_flux-analyzer_true_energy]: /home/assets/images/examples/simple_flux/analyzer_true_energy.png

## 試してみること

- ワールドボリューム内で、平面をターゲットからさらに遠ざけてみましょう。同じビーム条件で、粒子が平面を通過する回数を
  比較します。
- 2 つの位置で記録される粒子の種類を比較します。
