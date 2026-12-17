---
layout: default
permalink: /
lang: ja
human_reviewed: false
---

{% include gemc-logo.svg %}

<br/>

## Geant4 シミュレーションをより身近に


**GEMC** を使うと、[Geant4](https://geant4.web.cern.ch) ツールキットを用いて、粒子や放射線と物質との
相互作用を手軽に研究できます。
単純なものから複雑なものまで、さまざまな実験構成を直感的に設計できます。CAD データのインポート、高度な
対話型グラフィカルユーザーインターフェース、組み込みの線量計や粒子カウンター、カスタマイズ可能な
デジタイゼーションや磁場、ASCII、CSV、JSON、ROOT 形式での出力などの機能を利用できます。

ユーザーはジオメトリを Python で記述し、生成する粒子を指定して、
解析のために記録する物理量を選択します。  
シミュレーション自体は、コンパイル済みの C++ コードが Geant4 ツールキットを使って実行します。



<br/>

## 仕組み

Geant4 のオブジェクトやメソッドは、直感的に扱える量として抽象化されています。
たとえば、以下のわずか 10 行のコードで、脂肪組織からなる一辺 5 cm の立方体を作成し、
その内部の放射線量を測定できます。

```python
detector = GVolume("FatTissue22")
detector.mother = "root"
detector.description = "Body Fat Dosimeter 22"  # this could the 22nd item of an array of volumes
detector.make_box(2.5, 2.5, 2.5, "cm")          # if not specified, units is mm
detector.material = "G4_ADIPOSE_TISSUE_ICRP"    # Use the NIST material database
detector.color = "FAFAD2"                       # RRGGBB colors. Optional 7th number for opacity
detector.set_position(0, 0, 10)                 # move it to z=10 mm

detector.digitization = "dosimeter"             # assign built-in dosimeter digitization to this volume
detector.set_identifier("airdos", 22)           # in the output, the identifier will be 'airdos', this volume #22
detector.publish(cfg)
```


これらの定義に基づいて、GEMC は内部で以下の処理を行います。


| アルゴリズム                          | Geant4 での動作                                                                                        |
|--------------------------------------|--------------------------------------------------------------------------------------------------------|
| 立方体を作成して配置する              | `DetectorConstruction::Construct()` が物質、ソリッド、論理ボリューム、物理ボリュームを作成します。 |
| 線量計を感応検出器として定義する      | `G4VSensitiveDetector` を継承した `GSensitiveDetector` のインスタンスを生成します。 |
| 立方体に感応検出器を割り当てる        | `ConstructSDandField()` が感応検出器を論理ボリュームに割り当てます。 |
| ヒットの内容を定義する                | `G4VHit` を継承した `GHit` のインスタンスを生成します。 |
| 付与エネルギーを記録する              | `ProcessHits()` が `GHit` オブジェクトを作成し、データを格納します。 |
| 線量を計算する                        | `Event` および `Run` アクションが全スレッドからの寄与を集計します。 |
| 結果を保存する                        | 選択した出力プラグインが検出器 ID、付与エネルギー、線量を書き出します。 |
{: .zebra}


[ブラウザで例を試す](#try-gemc-in-your-browser) ·
[はじめに](/home/documentation/quickstart/) · [例を見る](/home/examples/)
[線量計の出力を見る](/home/documentation/sensitivity/dosimeter/)

<br/>


## 応用分野

- **放射線と医療**　例：[臓器の吸収線量を測定する](/home/examples/basic/cad)
- **宇宙と放射線遮蔽**
- **粒子検出器**　例：[シンプルなフラックス検出器](/home/examples/basic/simple_flux)？
- **光学**　例：[チェレンコフ光](/home/examples/optical/cherenkov)？
- **磁場**　例：[シンプルな双極磁石](/home/examples/fields/dipole)
- **教育**

<br/>

## ブラウザで GEMC を試す

**インストールは不要です。** バッジを選択すると Jupyter ノートブックが開きます。シミュレーションを実行し、
ジオメトリやビームを変更して、結果がどう変わるかを確認してください。

{% assign visible_examples = site.data.examples | where: "display", true %}

<table class="zebra compact-table">
  <tbody>
    {% for example in visible_examples %}
    <tr>
      <td>
        <a href="{{ example.binder }}" target="_blank" rel="noopener noreferrer">
          <img src="{{ example.badge }}" alt="{{ example.title }}">
        </a>
      </td>
      <td>{{ example.task | default: example.header }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>


<br/>

## シミュレーションを 3D で見る

各モデルを回転させて、さまざまな角度から確認できます。タイトルを選択すると例が開きます。
CLAS12 のモデルでは、実際の素粒子物理実験で使用されている個々の検出器を見ることができます。

{% assign gallery_examples = site.data.examples | where: "gallery", true %}

<div class="gallery-grid">
  {% for example in gallery_examples %}
    <article class="gallery-card">
      <h3 class="gallery-card-title">
        <a href="{{ example.link }}">
          {{ example.task | default: example.gallery_title | default: example.title }}
        </a>
      </h3>
      <iframe src="/home/assets/vtkjs-viewer.html?fileURL={{ example.vtksz }}"
        title="Interactive VTK.js view of {{ example.title }}"
        loading="lazy"></iframe>
      {% if example.header %}
        <p class="gallery-card-desc meta">{{ example.header }}</p>
      {% endif %}
    </article>
  {% endfor %}
</div>

<br/><br/>

## コードを書き、ジオメトリを可視化し、Geant4 でシミュレーションを実行して結果を解析する

以下の動画では、[シンプルなフラックス検出器](/home/examples/basic/simple_flux) で使用するコードを紹介します。
コードを実行すると、`pyVista` ですぐにジオメトリを確認できます。次に、GEMC を使ってそのジオメトリで
Geant4 シミュレーションを実行し、ヒットを収集して解析します。

メタンガスの標的を設定し、その後方にある検出器を通過する粒子を数える方法については、
[はじめに](/home/documentation/quickstart/) もご覧ください。

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

以下に抜粋した設定コードでは、標的の下流に薄い測定面を配置する方法を示します。
GEMC は、粒子がこの面を通過するたびに %%flux%% ヒットを記録します。

```python
# Place a thin scoring plane downstream of the target.
flux_z = 50
flux_dx = 1
flux_dim = world_size * 0.8

# Define the plane as an air box inside the world volume.
gvolume = GVolume("FluxPlane")
gvolume.mother = "root"
gvolume.description = "Flux Scoring Plane"
gvolume.make_box(flux_dim * 0.5, flux_dim * 0.5, flux_dx * 0.5)
gvolume.material = "G4_AIR"
gvolume.color = "FAFAD2"
gvolume.set_position(0, 0, flux_z)

# Turn the volume into a GEMC flux detector and tag its output column.
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
gvolume.publish(cfg)
```

<br/><br/>

## GEMC のワークフロー

実験構成を一度記述すれば、コードを再コンパイルすることなく何度でも自由に変更できます。
GEMC はジオメトリと物質の情報を、シミュレーションエンジンから独立した ASCII または SQLite 形式のデータベースに保存します。
同じモデルを別のビームで再利用したり、他の部分は固定したまま 1 つの構成要素だけを変更したりできます。

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC は結果を ASCII、CSV、JSON、ROOT のいずれかの形式で保存します。CSV または ROOT ファイルのデータをプロットするには `gemc-analyzer` を使用してください。

高度な用途では、検出器の応答、電子回路のエミュレーション、磁場、粒子源、出力形式に対応する C++ プラグインで
GEMC を拡張できます。

<br/><br/>

## ジオメトリのバリエーションとラン

同じ基本ジオメトリの異なるバージョンに、文字列（%%variation%%）または整数（%%run%%）でタグを付けることができます。
これらを使って、さまざまな構成で GEMC を実行したり、ジオメトリの経時変化を記録したりできます。
たとえば CLAS12 では、実験構成の選択に `rga_fall2018`、`rgm_summer2022` などを使用していました。
また、適切な校正定数の選択には %%run%% を使用していました。

{% include figure.html
src="/assets/images/clas12v.gif"
alt="Two target positions inside the CLAS12 Central Detector"
caption="The target moves while the rest of the CLAS12 Central Detector stays in place."
%}

<br/><br/>

## 最新ニュース

<div class="news-feed news-feed--compact news-feed--homepage">
  {% assign shown_posts = 0 %}

{% for post in site.posts %}
{% assign show_post = false %}
{% if post.categories contains "news" %}
{% assign show_post = true %}
{% elsif post.categories contains "release" %}
{% assign show_post = true %}
{% elsif post.categories contains "roadmap" %}
{% assign show_post = true %}
{% endif %}

    {% if show_post %}
      {% include news-card.html post=post compact=true %}
      {% assign shown_posts = shown_posts | plus: 1 %}
    {% endif %}

    {% if shown_posts == 3 %}
      {% break %}
    {% endif %}

{% endfor %}
</div>

<p class="news-links">
  <a href="{{ "/news/" | relative_url }}">すべてのニュース</a>
  ·
  <a href="{{ "/feed.xml" | relative_url }}">RSS フィード</a>
</p>

<br/><br/>

## GEMC の引用

GEMC を使用する場合は、必ず以下の論文を引用してください。

> M. Ungaro and the CLAS Collaboration, "The CLAS12 Geant4 simulation," *Nuclear Instruments and
> Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated
> Equipment* **959**, 163422 (2020). <https://doi.org/10.1016/j.nima.2020.163422>

BibTeX:

```bibtex
@article{UNGARO2020163422,
  title = {The CLAS12 Geant4 simulation},
  journal = {Nuclear Instruments and Methods in Physics Research Section A: Accelerators,
             Spectrometers, Detectors and Associated Equipment},
  volume = {959},
  pages = {163422},
  year = {2020},
  issn = {0168-9002},
  doi = {https://doi.org/10.1016/j.nima.2020.163422},
  url = {https://www.sciencedirect.com/science/article/pii/S0168900220300279},
  author = {M. Ungaro and {CLAS Collaboration}},
  keywords = {Geant4, GEMC, Simulation, Software, Database, Monte Carlo, CAD, STL, GDML, MYSQL, C++}
}
```

Bibitem:

```latex
\bibitem{UNGARO2020163422}
M. Ungaro and the CLAS Collaboration,
\newblock The CLAS12 Geant4 simulation.
\newblock Nuclear Instruments and Methods in Physics Research Section A \textbf{959}, 163422 (2020).
\newblock \doi{10.1016/j.nima.2020.163422}
```

<br/><br/>

## ソースコードとライセンス

[GEMC のソースコード](https://github.com/gemc/src) には
[Apache License, Version 2.0](/home/license/) が適用されます。帰属表示とサードパーティへの謝辞については
[NOTICE](/home/license/#notice) を参照してください。また、本ソフトウェアは Geant4、CLHEP、Qt、ROOT、
SQLite、Assimp など、それぞれ別のライセンスが適用されるサードパーティ製コンポーネントにも依存しています。

<br/><br/>

<hr/>

## Maurizio Ungaro からの個人的なメッセージ

CLAS12 の設計改良に取り組む中で、私は卓越した物理学者たちと一緒に仕事をする機会に恵まれました。
彼らは一人ひとりが、最新の技術を用いて複雑な検出器を設計し、試作、製作、試験を経て、
設置するまでの工程を熟知していました。
会議でアイデアを紙に描いていたときのことを、今でも覚えています。製作と設置が終わった後、
実験ホールであの鉛筆の線の一つひとつが形になっているのを目にして、感嘆したものです。

私は、こうした科学者たちに Geant4 シミュレーションに直接関わってほしいと考えていました。
ジオメトリや検出器の応答を自らの経験を通じて熟知していたのは、彼ら自身だったからです。Geant4 や C++ を
事前に学ばなくても、ボリュームを作成し、位置をずらしたり、別の物質を試したりできるようにしたかったのです。

それが、私が GEMC の開発を始めた理由です。分野を問わず、皆さんがプロジェクトを進め、疑問の答えを見つけるのに役立つことを願っています。

研究や教育で GEMC を使用している方は、どのような取り組みをされているのか、ぜひお聞かせください。
不明な点がある場合や、こんな例があると助かるというご要望があれば、ぜひ[私までご連絡ください](mailto:{{ site.email }})。
[問題を報告する](https://github.com/gemc/src/issues)こともできます。
