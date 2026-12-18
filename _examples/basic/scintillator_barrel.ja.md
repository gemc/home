---
layout: default
title: "Scintillator Barrel"
permalink: /examples/basic/scintillator_barrel.html
lang: ja
human_reviewed: false
---

# シンチレータバレル
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

大きな隙間を残さずに、シンチレータパドルを円筒の周囲に配置するにはどうすればよいでしょうか。

`distribute_on_circle` を使って、48 枚の台形パドルを等角度間隔で配置します。隣り合う面がほぼ接するように、
それぞれの幅を計算します。


{% assign example = site.data.examples | where: "title", "Scintillator Barrel" | first %}
この例はブラウザ上で実行できます。 [![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## クイックスタート

この例をカレントディレクトリにコピーします。
ジオメトリを作成し、3 イベントを実行するには、次のコマンドを使用します。

```shell
gemc-example basic/scintillator_barrel
cd scintillator_barrel
./scintillator_barrel.py
gemc scintillator_barrel.yaml
```

<br/>

## ジオメトリ

ジオメトリは `scintillator_barrel.py` で定義されています。ワールド（%%root%% という名前のボックス）には、
同一形状の 48 個の %%paddle%% ボリュームがリング状に配置されています。

- 各 %%paddle%% は `G4Trap` で定義される一般台形体（材質は %%G4_PLASTIC_SC_VINYLTOLUENE%%）で、
  幅の広い面を半径方向の外側に、幅の狭い面をビーム軸側に向けています。
- 隣り合うパドルの外側の面が隙間なくつながるように、弦の長さの公式を使ってパドルの寸法を決めます。
  - 外側の半幅：`pX  = (radius + pY) × sin(π/n)`
  - 内側の半幅：`pLTX = (radius − pY) × sin(π/n)`
- `distribute_on_circle(n=48, radius=400 mm, align=True, axis='z')` は、各コピーを z 軸の周りに
  7.5° 間隔で配置し、それぞれの位置に応じて回転させます。

`distribute_on_circle` の完全な API リファレンスと寸法の幾何学的な求め方については、
[構造ヘルパー](/home/documentation/geometry/structure)のドキュメントを参照してください。

インタラクティブビューア（48 枚のパドルからなるバレル全体）：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/scintillator_barrel/scintillator_barrel.vtksz"
  title="Interactive VTK.js view of the scintillator_barrel geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理リスト

デフォルトでは `QBBC` が使用されます。YAML ファイルの `phys_list: QBBC` で指定されています。

{% include notes/physics-list-note.md %}

<br/>

## ジェネレータ

粒子の運動学的パラメータは YAML ファイルで定義します。

```yaml
gparticle:
  - name: proton
    p: 500*MeV
    theta: 90*deg
    delta_phi: 360*deg
    multiplicity: 3
```

詳細については、[内部ジェネレータのドキュメント]( /home/documentation/generator/internal )も参照してください。

<br/>

## デジタイゼーション

各 %%paddle%% には、固有のパドル識別子とともに %%flux%% デジタイゼーションが割り当てられます。

```python
paddle.digitization = "flux"
# ...
v.set_identifier("paddle", i)
```

詳細については、[フラックスのドキュメント]( /home/documentation/sensitivity/flux )を参照してください。

<br/>

## `distribute_on_circle` API

`GVolume` の `distribute_on_circle` メソッドは、テンプレートボリュームを `n` 個複製し、指定した
半径 `radius` の円周上に配置します。`align=True` を指定すると、各コピーはさらに指定した軸の周りに
その位置に対応する角度 φᵢ だけ回転し、各パドルのローカル座標系が半径方向に揃います。

```python
for i, v in enumerate(paddle.distribute_on_circle(n, radius, align=True, axis='z')):
    v.set_identifier("paddle", i)
    v.publish(cfg)
```

このメソッドは、各角度位置に 1 つずつ配置された、互いに独立した `GVolume` のコピーのリストを返します。
各コピーには `<name>_i` という名前が付けられ、`(radius·cos φᵢ, radius·sin φᵢ, 0)` に配置されます。
完全な API リファレンスは、[構造ヘルパー](/home/documentation/geometry/structure)のドキュメントを参照してください。

<br/>

## 使い方

### 検出器の構築

Python スクリプト `scintillator_barrel.py` を使って検出器を構築します。デフォルトでは、検出器の構成は
`gemc.db` という名前の SQLite ファイルに保存されます。コマンドラインオプションでデータベースの種類、
バリエーション、ラン番号を指定できます。

詳細については、[ジオメトリの構築]( /home/documentation/geometry/geometry_building )も参照してください。

<br/>

### GEMC の実行

`scintillator_barrel.yaml` ファイルを使ってシミュレーションを実行します。対話モードで実行するには
`-gui` を追加します。

```shell
gemc scintillator_barrel.yaml -gui
```

必要に応じて `scintillator_barrel.yaml` を変更します。特に、イベント数の変更、スレッドの追加、
出力形式の選択などを行う場合は、このファイルを編集します。

<br/>

## イベントの実行

下図は、θ = 90° で 3 個の陽子を半径方向の外側に向けて放出した 1 イベントの実行後に、
バレルを軸方向から見たものです。各陽子は 1 枚のシンチレータパドルを通過します。

{% include figure.html
src="/assets/images/examples/scintillator_barrel/gemc_view.png"
caption="Scintillator barrel viewed end-on along the beam axis. Three protons at θ = 90°
travel radially outward, each depositing energy in one paddle."
%}

<br/>

## 出力

%%gstreamer%% オプションで出力ファイル名と出力形式を指定します。

```yaml
gstreamer:
  - format: csv
    filename: barrel
```

詳細については、[出力のドキュメント]( /home/documentation/output )も参照してください。

<br/>

## GEMC アナライザによるプロット

まず、イベント数を 1,000 に設定して GEMC を実行します。デフォルトの YAML 設定では、
アナライザ用の CSV ストリームが出力されます。

```shell
gemc scintillator_barrel.yaml -n=1000
```

ヒットごとの総エネルギー付与量をプロットします。

```shell
gemc-analyzer barrel_t0_digitized.csv totEdep --kind csv
```

![scintillator_barrel のヒットごとの総エネルギー付与量][scintillator_barrel-analyzer_totEdep]{:width="70%"}

[scintillator_barrel-analyzer_totEdep]: /home/assets/images/examples/scintillator_barrel/analyzer_totEdep.png

粒子トラックのエネルギーの真値をプロットします。

```shell
gemc-analyzer barrel_t0_true_info.csv E --kind csv --data true_info
```

![scintillator_barrel の粒子トラックのエネルギーの真値][scintillator_barrel-analyzer_true_energy]{:width="70%"}

[scintillator_barrel-analyzer_true_energy]: /home/assets/images/examples/scintillator_barrel/analyzer_true_energy.png

## 試してみること

- パドルの枚数を変更し、幅を再計算してみましょう。リングを軸方向から観察してください。
- パドルの枚数を固定したまま、半径を大きくしてみましょう。各パドルにはどれだけの幅が必要になるでしょうか。
