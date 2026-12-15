---
layout: default
title: "Torus ASCII Field Map"
permalink: /examples/fields/torus.html
lang: ja
human_reviewed: false
---

# Torus ASCII フィールドマップの例
<hr style="height:4px;border:0;background:#4a90e2;">

このフィールドの例では、`asciimap` フィールドプラグインを通じて読み込まれた phi 分割の ASCII フィールド
マップを表示します。フィールド領域を認識しやすくするため、透明なトーラス形状のボリュームを使用します。

{% assign example = site.data.examples | where: "title", "Torus ASCII Field Map" | first %}

<br/>

## クイックスタート

例をカレントディレクトリにコピーし、ジオメトリデータベースを構築して、フィールド表示を開きます。

{% include notes/example-copy-note.md example="fields/torus" %}

```shell
gemc-example fields/torus
cd torus
./torus.py
gemc torus.yaml -gui
```

<br/>

## ジオメトリ

ジオメトリは `torus.py` で定義されています。ワールドボリューム %%root%% には、%%mfield%% プロパティが
%%torus%% に設定された 1 つの透明なトーラス %%torus_field_volume%% が含まれています。

<br/>

## フィールドの定義

YAML ファイルは `torus_map.txt` を phi 分割の ASCII マップとして読み込みます。

```yaml
gfields:
  - name: torus
    type: asciimap
    symmetry: phi-segmented
    map: torus_map.txt
    field_unit: kilogauss
    interpolation: none
    integration_stepper: G4ClassicalRK4
    minimum_step: 1*mm
    coordinate1: "azimuthal,    4, 0*deg,  30*deg"
    coordinate2: "transverse,   6, 0*cm,   500*cm"
    coordinate3: "longitudinal, 6, 100*cm, 600*cm"
```

マップの最初の 3 列は %%azimuthal%%、%%transverse%%、%%longitudinal%% です。次の 3 列は kilogauss 単位の
%%Bx%%、%%By%%、%%Bz%% です。

<br/>

## フィールド表示

{% include figure.html
src="/assets/images/examples/torus/gemc_view.png"
caption="Torus ASCII-map display: a transparent torus with field lines from a phi-segmented map."
%}

<br/>

## 使い方

ファイル `torus.yaml` は `n: 0` を設定しているため、この表示シーンでは `/run/beamOn` は不要です。
設定されたフィールドを特定の点で確認するには `-fieldAt` を追加します。

```shell
gemc torus.yaml -fieldAt="250*cm 0*cm 350*cm"
```
