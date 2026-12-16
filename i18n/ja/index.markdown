---
layout: default
permalink: /
lang: ja
human_reviewed: false
---

{% include gemc-logo.svg %}

<br/>

## Geant4 シミュレーションをより身近に


**GEMC** は、粒子や放射線と物質との相互作用を研究するための [Geant4](https://geant4.web.cern.ch)
ツールキットを使いやすくします。GEMC のフレームワークは、複雑な実験装置の構成を直感的に扱えるように
設計されています。

ユーザーは Python でジオメトリを記述し、生成する粒子を指定して、
解析用に記録する物理量を選択します。  
シミュレーション自体は、Geant4 ツールキットを使用するコンパイル済みの C++ コードが実行します。

[ブラウザで例を試す](#try-gemc-in-your-browser) ·
[はじめに](/home/documentation/quickstart/) · [例を見る](/home/examples/)


<br/>

## 仕組み

以下の 10 行のコードで、一辺が 5 cm の立方体状の空気領域における吸収線量を測定できます。

```python
detector = GVolume("AirDosimeter")
detector.mother = "root"
detector.description = "Dosimeter #22"
detector.make_box(2.5, 2.5, 2.5, "cm")  # Half the length of each side
detector.material = "G4_AIR"
detector.color = "FAFAD2"
detector.set_position(0, 0, 10, "mm")

detector.digitization = "dosimeter"
detector.set_identifier("dosimeter", 22)
detector.publish(cfg)
```


これらの定義に基づいて、GEMC が以下の処理を自動的に行います。


| GEMC が行う処理                   | Geant4 での仕組み                                                                                      |
|-----------------------------------|--------------------------------------------------------------------------------------------------------|
| 立方体の構築と配置                | `DetectorConstruction::Construct()` がマテリアル、ソリッド、論理ボリューム、物理ボリュームを生成します。 |
| 感応検出器の定義                  | `GSensitiveDetector` が `G4VSensitiveDetector` を継承します。                                          |
| 立方体への感応検出器の割り当て    | `ConstructSDandField()` が感応検出器を論理ボリュームに割り当てます。                                  |
| 付与エネルギーの記録              | `ProcessHits()` が `G4VHit` から派生した `GHit` オブジェクトを更新します。                            |
| 線量の計算                        | `Event` と `Run` のアクションが、すべてのスレッドからの寄与を合算します。                             |
| 結果の保存                        | 選択した出力プラグインが、検出器 ID、付与エネルギー、線量を書き出します。                             |
{: .zebra}


[基本例 B1 を見る](/home/examples/basic/b1) ·
[線量計の出力を確認する](/home/documentation/sensitivity/dosimeter/)

<br/>


## 応用分野

- **放射線と医療**　例：[臓器の吸収線量の測定](/home/examples/basic/cad)
- **宇宙と放射線遮蔽**
- **粒子検出器**　例：[簡単なフラックス検出器](/home/examples/basic/simple_flux)
- **光学**　例：[チェレンコフ光](/home/examples/optical/cherenkov)
- **磁場**　例：[簡単な双極子磁石](/home/examples/fields/dipole)
- **教育**

[例の一覧](/home/examples) もあわせてご覧ください。

<br/>

## ブラウザで GEMC を試す

**インストールは不要です。** バッジを選択すると Jupyter ノートブックが開きます。シミュレーションを実行し、
ジオメトリやビームを変更して、結果がどう変わるかを確認してみてください。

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

各モデルを回転させて、さまざまな角度から観察できます。タイトルを選択すると、その例が開きます。
CLAS12 のモデルでは、実際の素粒子物理実験で使われている検出器を個別に見ることができます。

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

以下の動画では、[簡単なフラックス検出器](/home/examples/basic/simple_flux) の例で使用するコードを紹介します。
コードを実行すると、`pyVista` がすぐにジオメトリを可視化します。次に、GEMC を介して Geant4 で
このジオメトリを使ったシミュレーションを実行し、ヒットを収集して解析します。

メタンガスの標的を設定し、その下流に置いた検出器を通過する粒子を数える方法については、
[クイックスタート](/home/documentation/quickstart/) もあわせてご覧ください。

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

以下の設定コードの抜粋では、標的の下流に薄い計測面を配置する方法を示します。
GEMC は、粒子がこの面を横切るたびに %%flux%% ヒットを記録します。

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

実験構成を一度記述すれば、コードを再コンパイルせずに何度でも自由に変更できます。
GEMC は、シミュレーションエンジンとは別に、ジオメトリとマテリアルを ASCII 形式または SQLite 形式のデータベースに保存します。
同じモデルを異なるビームで再利用したり、他の部分を固定したまま 1 つの構成要素だけを変更したりできます。

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC は結果を ASCII、CSV、JSON、または ROOT 形式で保存します。CSV または ROOT ファイルのデータをプロットするには `gemc-analyzer` を使用します。

高度な用途では、検出器応答、電子回路のエミュレーション、磁場、粒子源、出力形式に対応する
C++ プラグインで GEMC を拡張できます。

<br/><br/>

## ジオメトリのバリエーションとラン

同じ基本ジオメトリの異なるバージョンに、文字列（%%variation%%）または整数（%%run%%）でタグを付けられます。
これらのタグを使って、さまざまな構成で GEMC を実行したり、ジオメトリの時間変化を記録したりできます。
たとえば CLAS12 では、`rga_fall2018`、`rgm_summer2022` などを使って実験構成を選択していました。
また、%%run%% を使って適切な較正定数を選択していました。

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
[Apache License, Version 2.0](/home/license/) が適用されます。帰属表示および第三者への謝辞については
[NOTICE](/home/license/#notice) を参照してください。本ソフトウェアは、Geant4、CLHEP、Qt、ROOT、SQLite、
Assimp など、個別のライセンスが適用されるサードパーティ製コンポーネントにも依存しています。

<br/><br/>

<hr/>

## Maurizio Ungaro からのメッセージ

CLAS12 の検出器を設計していた頃、私は幸運にも素晴らしい物理学者たちと一緒に仕事をする機会に恵まれました。
一人ひとりが、精巧な装置の設計から試作、製作、試験、設置までのすべてに精通していました。
会議の席で皆がアイデアを紙にスケッチしていた光景を今でも覚えています。後に完成した装置の中に、
あのとき鉛筆で描かれた線がそのまま形になっているのを見て、感嘆したものです。

ジオメトリや検出器の応答を身をもって知る彼らにこそ、Geant4 のシミュレーションに直接携わってほしいと
思いました。あらかじめ Geant4 や C++ を学ばなくても、ボリュームを作成し、
位置をずらしたり、別のマテリアルを試したりできるようにしたかったのです。

それが GEMC を始めた理由です。分野を問わず、皆さんがプロジェクトを進め、疑問への答えを見つける上で、GEMC がお役に立てば幸いです。

研究や教育で GEMC をお使いの方は、どのようなことに取り組んでいるのか、ぜひお聞かせください。
不明な点がある場合や、具体例が欲しい場合は、[私までご連絡ください](mailto:{{ site.email }})。
[問題を報告する](https://github.com/gemc/src/issues)こともできます。
