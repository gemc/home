---
layout: default
title: "CAD example"
permalink: /examples/basic/cad.html
lang: ja
human_reviewed: false
---

# CAD の例
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

肝臓モデル内部の線源から、心臓と肺にはどれだけの放射線が届くのでしょうか？

3 つの解剖学的モデルを STL メッシュとしてインポートし、肝臓内部に置いたイリジウム 192 線源から放出される光子を
シミュレートします。%%flux%% 検出器が各臓器での付与エネルギーを記録します。スクリプト
`plot_dose.py` はそれを吸収線量に変換し、シミュレートした光子に対応する照射時間を推定します。

この簡略化したモデルは、教育および研究のための小線源治療（ブラキセラピー）を説明するものです。臨床的な治療計画ではありません。

<br/>

## クイックスタート

この例を現在のディレクトリにコピーします。CAD 定義をアップロードし、200 イベントを実行して CSV 出力を生成し、
各臓器の線量をプロットするには、次のようにします。

```shell
gemc-example basic/cad
cd cad
./cad.py
gemc cad.yaml -n=200
./plot_dose.py
```

<br/>

## ジオメトリ

ジオメトリは `stls/cad__default.yaml` 内で宣言的に定義され、`cad.py` によって `gemc.db` にアップロードされます。

%%stls%% という名前の CAD システムには、次のものが含まれます。

- %%heart_NIH3D%%、血液材料でできた心臓メッシュ。
- %%respiratory_NIH3D%%、%%G4_LUNG_ICRP%% で作られた半透明の肺メッシュ。
- %%liver_NIH3D%%、軟組織の肝臓メッシュ。

`stls/cad__default.yaml` の各エントリは、メッシュファイル、材料、色、スケール、位置、識別子を設定します。
%%system%% の値は、`cad.yaml` 内の `gsystem` 名と、STL ファイルを含むディレクトリの両方に一致している必要があります。
3 つの臓器は y 軸上に中心を合わせ（各重心は `x = z = 0`）、y 軸に沿って積み重ねられています。肺メッシュは気管を下にして
作成されているため、z 軸まわりの 180° の `rotation` が付与され、正しい向きに起こされています。

詳細については、[CAD インポートのドキュメント](/home/documentation/geometry/cad_imports) も参照してください。

インタラクティブビューア：

<iframe
  src="/home/assets/vtkjs-viewer.html?fileURL=/home/assets/images/examples/cad/cad.vtksz"
  title="Interactive VTK.js view of the CAD organ geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## 物理リスト

デフォルトでは `FTFP_BERT` が使用され、YAML ファイル内で `phys_list: FTFP_BERT` によって選択されます。

{% include notes/physics-list-note.md %}

<br/>

## ジェネレータ

粒子の運動学は YAML ファイル内で定義されます。

```yaml
gparticle:
  - name: gamma
    p: 380*keV
    delta_p: 120*keV
    multiplicity: 300
    theta: 90*deg
    delta_theta: 90*deg
    randomThetaModel: cosine
    phi: 180*deg
    delta_phi: 180*deg
    vx: 0*mm
    vy: -140*mm
    vz: 0*mm
    delta_vx: 20*mm
    delta_vy: 20*mm
    delta_vz: 20*mm
    randomVertexModel: sphere
```

これは、肝臓に装填された臨床用の **イリジウム 192 HDR 小線源治療線源** をモデル化したものです。

- **エネルギー** — Ir-192 は線スペクトル（主要な線は 0.30～0.61 MeV）を放出します。ここでは、平均光子エネルギー
  約 0.38 MeV の光子で近似し、`delta_p` でスペクトル全体にわたってばらつかせています。
- **位置** — 頂点はワールド座標での肝臓の重心 `(0, -140, 0) mm` であり、装填されたドウェル領域を模擬するために
  半径約 35 mm の球内に一様に分布させています（`randomVertexModel: sphere` は `|delta_v|` を半径として使用します）。
  臓器は y 軸に沿って積み重ねられ（`x = z = 0`）、原点に心臓、そのすぐ下に肝臓、上に肺があります。
- **方向** — 等方的な 4π 放出：θ を 0～180° で `cosine` サンプリングし、φ を 0～360° で一様に組み合わせています。

詳細については、[内部ジェネレータのドキュメント](/home/documentation/generator/internal) も参照してください。

<br/>

## デジタル化

各臓器は `stls/cad__default.yaml` 内で %%flux%% 感応検出器として構成されます。

```yaml
defaults:
  digitization: flux

volumes:
  - name: heart_NIH3D
    identifier: "organ: 1"
```

%%flux%% デジタル化は **イベントモード** 検出器です。ヒットごとに 1 行の出力を書き出し、各行に臓器の
%%identifier%% と付与エネルギー %%totEdep%% を持たせます。これにより、1 回の実行で 3 つの臓器を個別に
分解できます。

> 組み込みの %%dosimeter%% デジタル化でも線量を計算できますが、これは **ランモード** 検出器であり、
> 同じ感応検出器名を共有するすべてのヒットを 1 つの合計レコードに蓄積します。3 つの臓器すべてが単一の
> `dosimeter` 名を共有するため、それらは 1 つの数値に集約されてしまいます。%%flux%% を使用すると、
> すべてのヒットに臓器ごとの識別情報が保持されます。

### 吸収線量

`plot_dose.py` は臓器ごとに付与エネルギーを合計し、それを臓器の質量で割って吸収線量を求めます。

$$
D_{\text{organ}} = \frac{\sum_i \mathrm{totEdep}_i}{m_{\text{organ}}},
\qquad
m_{\text{organ}} = \rho \, V_{\text{mesh}}
$$

ここで、和はその臓器のヒットにわたって取られ、\\(\rho\\) は割り当てられた材料密度（`gemc cad.yaml
-printSystemsMaterials` は血液、肺、軟組織の各材料についてそれぞれ 1.06、1.04、1.03 g/cm³ を報告します）、
\\(V_{\text{mesh}}\\) は CAD メッシュの体積（ネイティブの符号付き体積 × 一様な `scale` の 3 乗）です。
1 グレイは 1 キログラムあたり 1 ジュールであり、\\(1\,\mathrm{Gy} = 1\,\mathrm{J/kg}\\) です。

### 照射時間

シミュレーションは一定数の光子を放出します。対応する **実際の照射時間** は、放射能 \\(A\\) の Ir-192 線源が
その数の光子を放出するのに必要な時間です。光子収率を \\(Y\\)（崩壊あたりの光子数）とすると、線源は毎秒
\\(R = A\,Y\\) 個の光子を放出するので、\\(N_\gamma = N_{\text{events}} \times m\\) 個のシミュレート光子
（多重度 \\(m\\)）に対しては、次のようになります。

$$
R = A \, Y,
\qquad
t_{\text{rad}} = \frac{N_\gamma}{A \, Y}
$$

`plot_dose.py` のデフォルトは公称 HDR 線源であり、\\(A = 10\ \mathrm{Ci} = 3.7\times10^{11}\\) Bq、
\\(Y = 2.3\\) 個（崩壊あたりの光子数、ガンマ線の合計強度）です。どちらも `--activity` と `--yield` で調整できます。
線量と \\(t_{\text{rad}}\\) はともに \\(N_\gamma\\) に線形に比例するため、単位治療時間あたりの吸収線量
（線量率）は \\(D_{\text{organ}} / t_{\text{rad}}\\) であり、光子数（同等にドウェル時間）を増やすことで
完全な治療線量に到達できます。

詳細については、[線量計のドキュメント](/home/documentation/sensitivity/dosimeter) を参照してください。

<br/>

## 使い方

### 検出器の構築

Python スクリプト `cad.py` を使用して CAD 定義をアップロードします。このスクリプトは
`stls/cad__default.yaml` を読み込み、`gemc.db` という名前の SQLite ファイルにセットアップを保存します。

```shell
./cad.py
```

{% include notes/python-api-note.md %}

詳細については、[ジオメトリの構築](/home/documentation/geometry/geometry_building) も参照してください。

<br/>

### GEMC の実行

セットアップの実行には `cad.yaml` ファイルを使用できます。インタラクティブに実行するには `-gui` を追加します。

```shell
gemc cad.yaml -gui
```

必要に応じて `cad.yaml` を変更します。特に、粒子を追加したり、スレッド数を制御したり、出力を変更したりできます。

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/cad/gemc_view.png"
caption="CAD simulation: an Iridium-192 brachytherapy source inside the liver emits photons
isotropically, depositing dose in the imported liver, heart, and lung meshes."
%}

<br/>

## 出力

%%gstreamer%% オプションは出力ファイル名と形式を選択します。

```yaml
gstreamer:
  - format: csv
    filename: organs
```

{% include notes/output-note.md %}

詳細については、[出力のドキュメント](/home/documentation/output) も参照してください。

<br/>

## 各臓器の線量のプロット

flux CSV ストリームが書き出されるように、まず GEMC を実行します（イベント数を増やすと、リスク臓器の統計が向上します）。

```shell
gemc cad.yaml -n=200
```

次に、`plot_dose.py` で臓器ごとの線量をプロットします。このスクリプトは `organs_t0_digitized.csv` を読み込み、
臓器ごとの付与エネルギー、質量、線量を出力し、棒グラフを描画します。

```shell
./plot_dose.py                       # nominal 10 Ci Ir-192 source
./plot_dose.py --activity 5          # a weaker 5 Ci source (rescales the irradiation time)
./plot_dose.py --save organs_dose.png
```

![cad dose per organ][cad-dose_per_organ]{:width="70%"}

線源を宿す肝臓が群を抜いて最も大きな線量を吸収します。そのすぐ上の心臓と、積み重ねの最上部にある肺は、
はるかに少ない散乱線量を受けます。これが小線源治療を魅力的にしている局所性です。タイトルには、
シミュレートした光子数が表す Ir-192 の照射時間が報告されます（上記の [照射時間](#irradiation-time) を参照）。

[cad-dose_per_organ]: /home/assets/images/examples/cad/dose_per_organ.png


## GEMC Analyzer によるプロット

まず 200 イベントで GEMC を実行します。デフォルトの YAML ファイルは analyzer CSV ストリームを書き出します。

```shell
gemc cad.yaml -n=200
```

ヒットごとの付与総エネルギーをプロットします。

```shell
gemc-analyzer organs_t0_digitized.csv totEdep --kind csv
```

![cad total energy deposited per hit][cad-analyzer_totEdep]{:width="70%"}

[cad-analyzer_totEdep]: /home/assets/images/examples/cad/analyzer_totEdep.png

## 試してみること

- プロット内の臓器線量を比較してください。どの臓器が線源を含んでいますか？
- 異なる放射能でプロットスクリプトを再実行してください。変化するのは、シミュレートした光子に対する線量ですか、
  それともそれらが表す時間ですか？
