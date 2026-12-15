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

この例では、GEMC CAD ファクトリを使って 3 つの STL 臓器メッシュをインポートし、医療用の
小線源治療をモデル化します。**イリジウム192**の高線量率（HDR）線源を*肝臓の内部*に配置し、
光子を等方的に放出させます。各臓器は %%flux%% 感応型検出器であるため、堆積エネルギーが
臓器ごとに記録されます。`plot_dose.py` はこれを吸収線量と、それに相当する Ir-192 の
照射時間に換算します。

<br/>

## クイックスタート

この例を現在のディレクトリにコピーします。CAD 定義をアップロードし、200 イベントを実行して
CSV 出力を生成し、各臓器の線量をプロットするには、次のようにします。

{% include notes/example-copy-note.md example="basic/cad" %}

```shell
gemc-example basic/cad
cd cad
./cad.py
gemc cad.yaml -n=200
./plot_dose.py
```

<br/>

## ジオメトリ

ジオメトリは `stls/cad__default.yaml` 内で宣言的に定義され、`cad.py` によって `gemc.db` に
アップロードされます。

%%stls%% という名前の CAD システムには、次のものが含まれます。

- %%heart_NIH3D%%：血液を材料とする心臓メッシュ。
- %%respiratory_NIH3D%%：%%G4_LUNG_ICRP%% を材料とする半透明の肺メッシュ。
- %%liver_NIH3D%%：軟組織を材料とする肝臓メッシュ。

`stls/cad__default.yaml` の各エントリでは、メッシュファイル、材料、色、スケール、位置、
識別子を設定します。%%system%% の値は、`cad.yaml` の `gsystem` 名と、STL ファイルを含む
ディレクトリ名の両方に一致している必要があります。3 つの臓器は y 軸上に中心を置き
（各重心は `x = z = 0`）、y 軸に沿って上下に並べられます。肺メッシュは気管を下に向けて
作成されているため、z 軸まわりに 180° の `rotation` を適用して上下を正しい向きにしています。

詳しくは [CAD インポートのドキュメント](/home/documentation/geometry/cad_imports) も参照して
ください。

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

デフォルトでは `FTFP_BERT` が使用され、YAML ファイル内の `phys_list: FTFP_BERT` で指定されます。

{% include notes/physics-list-note.md %}

<br/>

## ジェネレータ

粒子の運動学的条件は YAML ファイル内で定義されます。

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

これは、肝臓内に挿入された臨床用の**イリジウム192 HDR 小線源治療線源**をモデル化しています。

- **エネルギー** — Ir-192 は線スペクトル（主要な輝線は 0.30–0.61 MeV）を放出します。ここでは
  平均光子エネルギーである約 0.38 MeV の光子で近似し、`delta_p` でエネルギー分布を広げて
  スペクトルの範囲をカバーしています。
- **位置** — 発生点はワールド座標系での肝臓の重心 `(0, -140, 0) mm` を中心とし、線源の
  停留領域を模擬するため、半径約 35 mm の球内に一様に分布させます（`randomVertexModel: sphere` は
  `|delta_v|` を半径として使用します）。臓器は y 軸に沿って上下に並べられ（`x = z = 0`）、
  心臓が原点に、肝臓がそのすぐ下に、肺が上に配置されます。
- **方向** — 全立体角 4π への等方放出です。0–180° の θ に対する `cosine` サンプリングと、
  0–360° の φ に対する一様サンプリングを組み合わせています。

詳しくは [内部ジェネレータのドキュメント](/home/documentation/generator/internal) も参照して
ください。

<br/>

## デジタイズ

各臓器は `stls/cad__default.yaml` 内で %%flux%% 感応型検出器として設定されています。

```yaml
defaults:
  digitization: flux

volumes:
  - name: heart_NIH3D
    identifier: "organ: 1"
```

%%flux%% デジタイズは**イベントモード**の検出器です。ヒットごとに 1 行を出力し、各行には
臓器の %%identifier%% と堆積エネルギー %%totEdep%% が含まれます。これにより、1 回の実行で
3 つの臓器を区別して集計できます。

> 組み込みの %%dosimeter%% デジタイズでも線量を計算できますが、これは**ランモード**の
> 検出器であり、同じ感応型検出器名を持つすべてのヒットを 1 つのレコードに合算します。
> 3 つの臓器すべてが同じ `dosimeter` 名を共有するため、結果は 1 つの数値に集約されます。
> %%flux%% を使うことで、すべてのヒットに臓器ごとの識別情報を保持できます。

### 吸収線量

`plot_dose.py` は臓器ごとの堆積エネルギーを合算し、臓器の質量で割って吸収線量を求めます。

$$
D_{\text{organ}} = \frac{\sum_i \mathrm{totEdep}_i}{m_{\text{organ}}},
\qquad
m_{\text{organ}} = \rho \, V_{\text{mesh}}
$$

ここで、和はその臓器のすべてのヒットについて取り、\\(\rho\\) は割り当てられた材料の密度です
（`gemc cad.yaml -printSystemsMaterials` は、血液、肺、軟組織の各材料について、それぞれ
1.06、1.04、1.03 g/cm³ を報告します）。\\(V_{\text{mesh}}\\) は CAD メッシュの体積
（元の符号付き体積 × 一様な `scale`³）です。1 グレイは 1 キログラムあたり 1 ジュールであり、
\\(1\,\mathrm{Gy} = 1\,\mathrm{J/kg}\\) です。

### 照射時間

シミュレーションでは一定数の光子を放出します。対応する**実際の照射時間**は、
放射能 \\(A\\) の Ir-192 線源がその数の光子を放出するのに要する時間です。光子収率
\\(Y\\)（1 崩壊あたりの光子数）を用いると、線源は毎秒 \\(R = A\,Y\\) 個の光子を放出するため、
シミュレーションの光子数が \\(N_\gamma = N_{\text{events}} \times m\\) 個（多重度 \\(m\\)）の場合：

$$
R = A \, Y,
\qquad
t_{\text{rad}} = \frac{N_\gamma}{A \, Y}
$$

`plot_dose.py` はデフォルトで、公称放射能 \\(A = 10\ \mathrm{Ci} = 3.7\times10^{11}\\) Bq の
HDR 線源と、Ir-192 の 1 崩壊あたり \\(Y = 2.3\\) 個の光子収率（各ガンマ線の放出強度の合計）を
使用します。これらはそれぞれ `--activity` と `--yield` で調整できます。線量と
\\(t_{\text{rad}}\\) はいずれも \\(N_\gamma\\) に比例するため、単位治療時間あたりの吸収線量
（線量率）は \\(D_{\text{organ}} / t_{\text{rad}}\\) となり、光子数（または、それに相当する
線源停留時間）を増やすことで、治療に必要な線量に到達します。

詳しくは [線量計のドキュメント](/home/documentation/sensitivity/dosimeter) を参照してください。

<br/>

## 使い方

### 検出器の構築

CAD 定義をアップロードするには、Python スクリプト `cad.py` を使用します。このスクリプトは
`stls/cad__default.yaml` を読み込み、`gemc.db` という名前の SQLite ファイルに構成を保存します。

```shell
./cad.py
```

{% include notes/python-api-note.md %}

詳しくは [ジオメトリの構築](/home/documentation/geometry/geometry_building) も参照してください。

<br/>

### GEMC の実行

ファイル `cad.yaml` を使って、この構成で実行できます。対話的に実行するには `-gui` を追加します。

```shell
gemc cad.yaml -gui
```

必要に応じて `cad.yaml` を変更してください。特に、粒子の追加、スレッド数の制御、
出力の変更などができます。

<br/>

## イベントの実行

{% include figure.html
src="/assets/images/examples/cad/gemc_view.png"
caption="CAD simulation: an Iridium-192 brachytherapy source inside the liver emits photons
isotropically, depositing dose in the imported liver, heart, and lung meshes."
%}

<br/>

## 出力

%%gstreamer%% オプションで出力ファイル名と形式を選択します。

```yaml
gstreamer:
  - format: csv
    filename: organs
```

{% include notes/output-note.md %}

詳しくは [出力のドキュメント](/home/documentation/output) も参照してください。

<br/>

## 各臓器の線量のプロット

まず GEMC を実行して flux の CSV ストリームを出力します（イベント数を増やすと、
リスク臓器での統計精度が向上します）。

```shell
gemc cad.yaml -n=200
```

次に、`plot_dose.py` で臓器ごとの線量をプロットします。このスクリプトは
`organs_t0_digitized.csv` を読み込み、臓器ごとの堆積エネルギー、質量、線量を表示し、
棒グラフを描画します。

```shell
./plot_dose.py                       # nominal 10 Ci Ir-192 source
./plot_dose.py --activity 5          # a weaker 5 Ci source (rescales the irradiation time)
./plot_dose.py --save organs_dose.png
```

![CAD の臓器ごとの線量][cad-dose_per_organ]{:width="70%"}

線源がある肝臓の吸収線量は圧倒的に大きく、そのすぐ上にある心臓と最上部にある肺が受ける
散乱線による線量は、はるかに小さくなります。この線量の局在性が、小線源治療の利点です。
タイトルには、シミュレーションの光子数に相当する Ir-192 の照射時間が表示されます
（上記の [照射時間](#irradiation-time) を参照）。

[cad-dose_per_organ]: /home/assets/images/examples/cad/dose_per_organ.png


## GEMC アナライザでのプロット

まず GEMC で 200 イベントを実行します。デフォルトの YAML ファイルでは、アナライザ用の
CSV ストリームが出力されます。

```shell
gemc cad.yaml -n=200
```

ヒットごとの総堆積エネルギーをプロットします。

```shell
gemc-analyzer organs_t0_digitized.csv totEdep --kind csv
```

![CAD のヒットごとの総堆積エネルギー][cad-analyzer_totEdep]{:width="70%"}

[cad-analyzer_totEdep]: /home/assets/images/examples/cad/analyzer_totEdep.png
