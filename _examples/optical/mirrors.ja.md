---
layout: default
title: "Mirrors"
permalink: /examples/optical/mirrors.html
lang: ja
human_reviewed: false
---

# ミラーの例
<hr style="height:4px;border:0;background:#4a90e2;">

この例では、GEMC の光学表面（「ミラー」）を紹介します。エネルギーがいずれも 1 GeV の 3 個の電子が、
それぞれ異なる反射板の中心に向かって、低屈折率のガスラジエータを通過します。チェレンコフ光子は、
各電子の進行方向を中心とする狭い前方円錐内を進み、その電子に対応する反射板に到達します。
各反射板は、それぞれ異なるミラー定義を示しています。

* %%polished_metal%% - 明示的な反射率テーブルを持つ `dielectric_metal` / `polished` / `unified` の
  スキンサーフェス。典型的な金属被膜ミラーです。
* %%rough_metal%% - 同じスキンサーフェスに `ground` の表面仕上げを適用したもの。反射光は鏡面反射ローブ
  （%%specularlobe%% = 1）に分布し、そのぼけの大きさは %%sigmaAlpha%% で設定されます。
* %%semi_transparent%% - ラジエータと反射板の間の**ボーダーサーフェス**として定義されたハーフミラー。
  光子の 60% が反射され、30% が反射板を透過し（%%transmittance%%）、10% が吸収されます。

各反射板は、対応する上流側の光子検出パネルへ光子を反射して戻します。各パネルは %%gPhotonDetector%% による
デジタイゼーションを使用し、対応するミラーと同じ色で描画されます。これにより、各パネルの条件は同一となり、
反射の違いのみが現れます。4 枚目のパネルは、半透明板の後方にある大きなギャップを通過した透過光子を
カウントします。典型的な相対光子数（平面パネル = 1）は次のとおりです。

| パネル | 表面 | 相対光子数 |
|---|---|---|
| 平面（金色） | 研磨面、R = 0.90 | 1.00 |
| 粗面（トマト色） | 鏡面反射ローブ、sigmaAlpha = 0.03 | 約 0.99（像のぼけ、わずかな漏れ） |
| 半透明（青色） | 反射、R = 0.60 | 約 0.69（= 0.60 / 0.90） |
| 後方（青色） | 透過、T = 0.30 | 約 0.37（= 0.30 / 0.90） |

<br/>

## クイックスタート

この例を現在のディレクトリにコピーします。
ジオメトリを作成し、10 イベントを実行して CSV 出力ファイルを生成するには、次を実行します。

{% include notes/example-copy-note.md example="optical/mirrors" %}

```shell
gemc-example optical/mirrors
cd mirrors
./mirrors.py
gemc mirrors.yaml -n=10
```

<br/>

## ジオメトリ

ジオメトリは `mirrors.py` で定義されています。ワールドボリューム %%root%% には、体積 1 m^3 のガスラジエータ
（%%radiatorGas%%、屈折率が約 1.001 のデモ用ガス）が含まれます。ラジエータの内部には、次のものがあります。

* ラジエータ中央部にある 3 枚の薄い板。スキンミラーを設定した 2 枚のアルミニウム板と、
  %%semi_transparent%% ボーダーサーフェスの対象となる半透明板です。半透明板は、透過光子が
  影響を受けずに進み続けるように、ラジエータと同じガスで構成されています。
* 3 枚の上流側光子検出パネル。それぞれが 1 枚の反射板に位置を合わせて配置され、対応するミラーの
  色で描画され、その反射板で反射された光子を収集します。
* 半透明板の後方にある長い透過ギャップ。光学的な真空（屈折率 1）で満たされているため、
  電子はギャップ内でチェレンコフ光を放射せず、透過光子がギャップを横切る様子を
  観察できます。
* ギャップの終端にある 4 枚目のパネル。透過光子を収集します。

インタラクティブビューア：

{% assign mirrors_vtk = "/assets/images/examples/mirrors/mirrors.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ mirrors_vtk }}"
  title="Interactive VTK.js view of the mirrors geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/mirrors/gemc_view.png"
caption="Mirrors simulation with 1 generated event."
%}

<br/>

## ミラーの定義

各ミラーは、ジオメトリとともにパブリッシュされる `GMirror` です。

```python
polished = GMirror("polished_metal")
polished.type = "dielectric_metal"
polished.finish = "polished"
polished.model = "unified"
polished.border = "SkinSurface"
polished.photonEnergy = "2.0*eV 3.0*eV 4.0*eV 5.0*eV 6.0*eV"
polished.reflectivity = "0.90 0.90 0.89 0.88 0.87"
polished.publish(cfg)
```

ボリュームは、これらのミラーを名前で参照します。

```python
plate.mirror = "polished_metal"
```

全フィールドのリファレンスについては、[ミラーのドキュメント](/home/documentation/optical/mirrors)
を参照してください。

<br/>

## 物理

ステアリングカードで光学物理を有効にします。

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics
```

この例を実行すると、GEMC が作成した光学表面の情報が出力されます。

```text
G4World: created optical surface <mirrors/polished_metal> type <dielectric_metal>,
finish <polished>, model <unified>
G4World: created 3 optical surfaces, attached to 2 skin and 1 border logical surfaces
```


## GEMC Analyzer によるプロット

まず、GEMC で 10 イベントを実行します。デフォルトの YAML ファイルの設定では、解析用の CSV ストリームが出力されます。

```shell
gemc mirrors.yaml -n=10
```

### パネルごとの y 対 x

以下のプロットは、光学光子のヒット位置を %%panel%% ごとに分けて示しています。後方の透過光検出パネルは、
半透明ミラーの反射光検出パネルのプロットとは別のプロットで示しています。各画像に表示されるカウント数は、
真値情報ストリームから選択された行数です。

| | |
|:---:|:---:|
| ![平面パネルの y 対 x][mirrors-flat-panel-yvsx] | ![粗面パネルの y 対 x][mirrors-rough-panel-yvsx] |
| 平面ミラーの反射光検出パネル<br>カウント数 = 2,445 | 粗面ミラーの反射光検出パネル<br>カウント数 = 2,269 |
| ![半透明ミラーのパネルの y 対 x][mirrors-semi-panel-yvsx] | ![後方パネルの y 対 x][mirrors-back-panel-yvsx] |
| 半透明ミラーの反射光検出パネル<br>カウント数 = 1,681 | 後方の透過光検出パネル<br>カウント数 = 918 |

[mirrors-flat-panel-yvsx]: /home/assets/images/examples/mirrors/flat_panel_y_vs_x.png
[mirrors-rough-panel-yvsx]: /home/assets/images/examples/mirrors/rough_panel_y_vs_x.png
[mirrors-semi-panel-yvsx]: /home/assets/images/examples/mirrors/semi_panel_y_vs_x.png
[mirrors-back-panel-yvsx]: /home/assets/images/examples/mirrors/back_panel_y_vs_x.png
