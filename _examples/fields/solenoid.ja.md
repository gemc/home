---
layout: default
title: "Solenoid ASCII Field Map"
permalink: /examples/fields/solenoid.html
lang: ja
human_reviewed: false
---

# ソレノイド ASCII 磁場マップの例
<hr style="height:4px;border:0;background:#4a90e2;">

この磁場の例では、`asciimap` 磁場プラグインで読み込んだ円筒座標系の ASCII 磁場マップを表示します。
マップファイルは意図的に小さくしてあるため、例の内容を確認したり変更したりするのが容易です。

{% assign example = site.data.examples | where: "title", "Solenoid ASCII Field Map" | first %}

<br/>

## クイックスタート

例をカレントディレクトリにコピーし、ジオメトリデータベースをビルドして、磁場表示を開きます。

{% include notes/example-copy-note.md example="fields/solenoid" %}

```shell
gemc-example fields/solenoid
cd solenoid
./solenoid.py
gemc solenoid.yaml -gui
```

<br/>

## ジオメトリ

ジオメトリは `solenoid.py` で定義されています。ワールドボリューム %%root%% には、1 つの透明なチューブ
%%solenoid_field_tube%% が含まれており、その %%mfield%% プロパティは %%solenoid%% に設定されています。

<br/>

## 磁場の定義

この YAML ファイルは、`solenoid_map.txt` を cylindrical-z 形式の ASCII マップとして読み込みます。

```yaml
gfields:
  - name: solenoid
    type: asciimap
    symmetry: cylindrical-z
    map: solenoid_map.txt
    field_unit: T
    interpolation: linear
    coordinate1: "transverse,   4, 0*m, 3*m"
    coordinate2: "longitudinal, 7, -3*m, 3*m"
```

マップの最初の 2 列は %%transverse%% と %%longitudinal%% です。次の 2 列は、テスラ単位で表した
磁場の横方向成分と縦方向成分です。

<br/>

## 磁場表示

{% include figure.html
src="/assets/images/examples/solenoid/gemc_view.png"
caption="Solenoid ASCII-map display: a transparent tube with field lines from a cylindrical map."
%}

<br/>

## 使い方

ファイル `solenoid.yaml` では `n: 0` が設定されているため、この表示シーンには `/run/beamOn` は不要です。
設定した磁場をある点で確認するには、`-fieldAt` を追加します。

```shell
gemc solenoid.yaml -fieldAt="1*m 0*m 0*m"
```
