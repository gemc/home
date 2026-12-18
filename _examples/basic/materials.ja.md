---
layout: default
title: "Materials"
permalink: /examples/basic/materials.html
lang: ja
human_reviewed: false
---

# マテリアルの例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

水や混合物、あるいは光を放出する物質をどのように記述すればよいでしょうか。

Geant4 の既存のマテリアルを使用するか、原子数または質量分率を指定して独自のマテリアルを定義します。
さらに光学特性を追加すると、シンチレーション光やチェレンコフ光をシミュレートできます。

<br/>

{% assign example = site.data.examples | where: "title", "Materials" | first %}
この例はブラウザで実行できます：[![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

## クイックスタート

この例を現在のディレクトリにコピーします。
ジオメトリを作成して 10 イベントを実行するには、次のコマンドを使用します。

```shell
gemc-example basic/material
cd material
./materials.py
gemc materials.yaml -n=10
```

<br/>

## ジオメトリ

ジオメトリは `materials.py` で定義されています。

ワールド（%%root%% という名前のボックス）内には、同じ形状のチューブが 5 本、z 軸に沿って配置されています。
各チューブは直径 10 cm、厚さ 1 cm で、z = 0 から 3 cm の間隔を空けて並んでいます。
異なるのは色とマテリアルの定義だけです。

| チューブ | ボリューム名 | マテリアル | 定義方法 |
|------|-------------|----------|-------------------|
| 1 | %%tube_carbon%% | %%G4_C%% | Geant4 組み込み（黒鉛） |
| 2 | %%tube_water%% | %%custom_water%% | 分子組成（H2O） |
| 3 | %%tube_mixture%% | %%air_water_mixture%% | 質量分率（空気 80%、水 20%） |
| 4 | %%tube_scintillator%% | %%my_scintillator%% | シンチレーション特性を持つ NaI に類似した物質 |
| 5 | %%tube_optical%% | %%optical_glass%% | 屈折率を設定した SiO2 |


インタラクティブビューア：

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/materials/material.vtksz"
  title="Interactive VTK.js view of the materials geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>


## マテリアルの定義

### チューブ 1 — Geant4 組み込みマテリアル

最も簡単な方法は、
[Geant4 マテリアルデータベース](https://geant4.web.cern.ch/documentation/dev/bfad_html/ForApplicationDevelopers/Appendix/materialNames.html)
に登録されている名前を `gvolume.material` に直接割り当てることです。

```python
tube1.material = "G4_C"
```

`GMaterial` オブジェクトは不要です。GEMC が実行時に名前を解決します。

<br/>

### チューブ 2 — 分子組成

`GMaterial` と `addNAtoms` を使って、化学式に含まれる原子の種類とそれぞれの個数を指定します。

```python
water = GMaterial("custom_water")
water.description = "Water defined by molecular composition (H2O)"
water.density = 1.0          # g/cm3
water.addNAtoms("H", 2)
water.addNAtoms("O", 1)
water.publish(cfg)
```

原子の総数は 1 より大きくなければなりません。

<br/>

### チューブ 3 — 質量分率

`addMaterialWithFractionalMass` を使って、質量分率を指定して既存のマテリアルを混合します。
質量分率の合計はちょうど 1 になるようにしてください。

```python
mixture = GMaterial("air_water_mixture")
mixture.description = "80% air / 20% water mixture"
mixture.density = 0.9601     # g/cm3
mixture.addMaterialWithFractionalMass("G4_AIR",   0.80)
mixture.addMaterialWithFractionalMass("G4_WATER", 0.20)
mixture.publish(cfg)
```

<br/>

### チューブ 4 — シンチレーション特性

`photonEnergy` とシンチレーション関連のフィールドを設定すると、光学光子の放出が有効になります。
エネルギーに依存する各物理量のデータ点数は、`photonEnergy` のデータ点数と一致させる必要があります。

```python
scintillator = GMaterial("my_scintillator")
scintillator.density = 3.67   # g/cm3
scintillator.addNAtoms("Na", 1)
scintillator.addNAtoms("I",  1)
scintillator.photonEnergy       = "2.0*eV 2.5*eV 3.0*eV 3.5*eV 4.0*eV"
scintillator.fastcomponent      = "1.0 0.9 0.8 0.7 0.6"
scintillator.slowcomponent      = "0.5 0.4 0.3 0.2 0.1"
scintillator.scintillationyield = 38000   # photons/MeV
scintillator.resolutionscale    = 1.0
scintillator.fasttimeconstant   = 6       # ns
scintillator.slowtimeconstant   = 88      # ns
scintillator.yieldratio         = 0.8
scintillator.birksConstant      = 0.00152
scintillator.publish(cfg)
```


<br/>

### チューブ 5 — 屈折率（チェレンコフ放射）

`photonEnergy` と `indexOfRefraction` を設定し、必要に応じて `absorptionLength` も設定すると、
マテリアル中でのチェレンコフ放射が有効になります。これは
[チェレンコフ放射の例](/home/examples/optical/cherenkov) と同じ手法です。

```python
optical_glass = GMaterial("optical_glass")
optical_glass.density = 2.5   # g/cm3
optical_glass.addNAtoms("Si", 1)
optical_glass.addNAtoms("O",  2)
optical_glass.photonEnergy      = "2.0*eV 3.0*eV 4.0*eV 5.0*eV"
optical_glass.indexOfRefraction = "1.458 1.466 1.476 1.490"
optical_glass.absorptionLength  = "3*m 3*m 3*m 3*m"
optical_glass.publish(cfg)
```

<br/>

## 物理リスト

シンチレーションおよびチェレンコフ放射によって発生する光学光子を追跡するため、
YAML ファイルで `FTFP_BERT + G4OpticalPhysics` が選択されています。

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics
```

{% include notes/physics-list-note.md %}

<br/>

## ジェネレータ

粒子の運動学的条件は YAML ファイルで定義されています。

```yaml
gparticle:
  - name: proton
    p: 2000*MeV
    vz: -2*cm
    delta_vx: 0.1*cm
    delta_vy: 0.1*cm
    multiplicity: 1
```

詳細については、[内部ジェネレータのドキュメント]( /home/documentation/generator/internal ) も参照してください。

<br/>

## 使い方

### 検出器の構築

```shell
./materials.py
```

詳細については、[ジオメトリの構築]( /home/documentation/geometry/geometry_building ) も参照してください。

<br/>

### GEMC の実行

```shell
gemc materials.yaml -n=10
```

シーンの注釈や装飾は `annotations.yaml` に保存されています。シンプルな表示にするにはメインの YAML ファイルだけを指定し、
ラベルやスケールバーも表示するには両方の YAML ファイルを指定します。

```shell
gemc materials.yaml -n=10
gemc materials.yaml annotations.yaml -n=10
```

対話モードで実行するには `-gui` を追加します。

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/materials/gemc_view.png"
caption="Materials simulation: particles traversing the material samples."
%}

<br/>

## 出力

YAML ファイルでは 2 つの出力ストリームが設定されています。

```yaml
gstreamer:
  - format: csv
    filename: material
```

詳細については、[出力のドキュメント]( /home/documentation/output ) も参照してください。

## 試してみよう

- 組み込みの水の定義と、水素と酸素を使って作成した水の定義を比較してみましょう。それぞれの密度を確認してください。
- 混合物の各成分の質量分率を、合計が 1 になるように変更してみましょう。変更後はどの成分が
  質量の大部分を占めていますか。
