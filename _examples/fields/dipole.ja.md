---
layout: default
title: "Dipole Field"
permalink: /examples/fields/dipole.html
lang: ja
human_reviewed: false
---

# ダイポール磁場の例
<hr style="height:4px;border:0;background:#4a90e2;">

この磁場の例では、`gmultipoles` による理想的な横方向のダイポール磁場を表示します。
単一のボリュームへの磁場の関連付けや、起動時の磁力線表示オプションを確認するのに役立ちます。

{% assign example = site.data.examples | where: "title", "Dipole Field" | first %}

<br/>

## クイックスタート

例を現在のディレクトリにコピーし、ジオメトリデータベースを構築して、磁場表示を開きます。

{% include notes/example-copy-note.md example="fields/dipole" %}

```shell
gemc-example fields/dipole
cd dipole
./dipole.py
gemc dipole.yaml -gui
```

<br/>

## ジオメトリ

ジオメトリは `dipole.py` で定義されています。ワールドボリューム %%root%% には、
%%mfield%% プロパティが %%dipole%% に設定された透明なボックス %%dipole_field_box%% が1つ含まれています。

<br/>

## 磁場の定義

YAML ファイルでは、z 軸まわりに 30 度回転させた 2 T のダイポール磁場を定義しています。

```yaml
gmultipoles:
  - name: dipole
    pole_number: 2
    strength: 2
    rotaxis: z
    rotation_angle: "30*deg"
```

表示オプションでは、80 本の磁力線と補助ジオメトリのエッジを表示するように指定しています。

```yaml
show_field_lines: 80
show_auxiliary_edges: true
```

<br/>

## 磁場の表示

{% include figure.html
src="/assets/images/examples/dipole/gemc_view.png"
caption="Dipole field display: a transparent field box with ideal transverse field lines."
%}

<br/>

## 使用方法

ファイル `dipole.yaml` では `n: 0` が設定されているため、この表示シーンでは `/run/beamOn` は不要です。
設定された磁場を特定の点で確認するには、`-fieldAt` を追加します。

```shell
gemc dipole.yaml -fieldAt="0*cm 0*cm 0*cm"
```
