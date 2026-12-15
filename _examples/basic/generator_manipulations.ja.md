---
layout: default
title: "Generator manipulations"
permalink: /examples/basic/generator_manipulations.html
lang: ja
human_reviewed: false
---

# ジェネレータの操作
<hr style="height:4px;border:0;background:#4a90e2;">

これらの例では GEMC 0.5 以降を使用してください。
実行ファイルと Python 環境については[インストールガイド]({{ site.baseurl }}/installation/)を参照してください。

11 個の独立したステアリングカードで、頂点のスメアリング、固定角度、角度サンプリングを個別に扱います。
各カードは、ターゲットでのイベントを表現するために、同じ小さなチューブ状ターゲット内で 1 GeV の geantino を 1 個生成します。
以下のプロットは、新たに実行したシミュレーションから得られたものです。
カードごとに 5,000 回の粒子生成を行い、プロット作成前に生成粒子の記録と照合しています。各ケースには、
それぞれ 100 イベントを表示した GEMC ビューも含まれています。

{% assign source = "https://github.com/gemc/src/tree/main/examples/basic/generator_manipulations" %}
{% assign source_files = source | replace: "/tree/", "/blob/" %}
{% assign cases = site.data.generator_cases %}

ジオメトリ、YAML カードの全文、自動チェックを含む[サンプルのソースを参照してください]({{ source }})。

## クイックスタート

GEMC のインストール先からサンプルをコピーし、ASCII 形式のジオメトリを生成します。

{% include notes/example-copy-note.md example="basic/generator_manipulations" %}

```shell
gemc-example basic/generator_manipulations
cd generator_manipulations
python generator_manipulations.py -f ascii
gemc uniform_z.yaml -gui
```

GUI の beam-on コントロールでイベントを生成し、Analyzer を開きます。XY スメアリングのカードでは、
Y 対 X の 2D プロットを 1 つ用意します。Z スメアリングと固定角度ではヒストグラムを 3 つ、その他のカードではプロットを 4 つ用意します。
すべてのカードで、複数回の beam-on 呼び出しにわたる累積が有効になっています。GUI の Analyzer には Qt Charts が必要です。
どのカードも、%%-gui%% なしで実行すると、代わりに乱数シードを設定した 5,000 イベントの CSV サンプルを生成します。

```shell
gemc uniform_z.yaml
```

各カードには固有の出力プレフィックスがあります。たとえば %%uniform_z%% は、生成時の頂点をターゲットが正確に記録していることを
確認するために使用する、生成粒子情報と真値情報の CSV ストリームを出力します。

## ジオメトリと記録される量

真空のワールドには、原点を中心とする液体水素のチューブが 1 本あり、半径は 25 mm、全長は
40 mm です。内部の飛跡が透けて見えるように、不透明度 20% で表示されます。
このチューブの %%flux%% 感度設定により、内部で発生した粒子が記録されます。スメアリングは、ターゲットでのイベントの
生成頂点を表現します。
geantino は散乱せず、二次粒子も生成しません。%%recordZeroEdep: true%% により、そのターゲットヒットが保持されます。
そのため、これらの設定では、生成した粒子 1 個につき 1 つのヒットが得られます。

{% include figure.html
src="/assets/images/examples/generator_manipulations/gemc_view.png"
alt="Geantinos originating at smeared vertices inside the transparent cylindrical target"
caption="The shared tube target with 100 events from the uniform-Z card, rendered by GEMC."
%}

{% assign vtk = "/assets/images/examples/generator_manipulations/generator_manipulations.vtksz" %}
<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ vtk }}"
  title="Interactive view of the tube target"
  width="100%" height="420" loading="lazy"
  style="border:1px solid #d0d7de;">
</iframe>

頂点プロットには、ターゲットの真値情報にある %%vx%%、%%vy%%、%%vz%% を mm 単位で使用します。これらは
トラックの元の頂点です。一方、%%avgx%%、%%avgy%%、%%avgz%% の各フィールドは、ターゲット内部での位置を表します。
角度プロットには、保存された運動量成分 %%px%%、%%py%%、%%pz%% を MeV/c 単位で使用します。

ウェブサイトの図は、各カードの %%ganalysis%% ブロックで定義された変数とレイアウトに従い、
`pygemc` の Analyzer のプロット関数で作成されています。GUI に表示されるものと同じデータフィールドをオフラインでプロットしたものです。
ウェブサイトの Z スメアリングの図では、2 列にまたがる Z ヒストグラムの上に X と Y のヒストグラムを配置し、固定角度の図では
3 つのヒストグラムを 1 行に並べます。GUI は単一パネルまたは 4 スロットのレイアウトを使用します。

## 頂点のケース

スメアリングのカードでは、ランダムなオフセットが公称位置に加算されることを示すため、中心を (2, -3, 0) mm にずらしています。
Z スメアリングでは theta = 90 度、XY および球内のスメアリングでは theta = 45 度を使用します。
すべての頂点スメアリングのカードで phi = 90 度を使用します。
一様分布およびガウス分布による XY スメアリングでは、2 つの横方向座標を互いに独立に変化させ、Y 対 X の 2D
マップを表示します。uniform-Z と Gaussian-Z の個別のカードでは、縦方向の広がりを単独で扱います。

- %%uniform%%: ゼロでない %%delta_vx%%、%%delta_vy%%、%%delta_vz%% はそれぞれ、その中心からの半幅です。
- %%gaussian%%: 各 delta は標準偏差です。1 次元プロットの表示範囲は 5 シグマです。
  この表示範囲によって生成範囲が打ち切られることはありません。ガウス分布による Z スメアリングでは sigma = 3 mm を使用するため、
  ターゲットの半長は 6 シグマを超えます。ガウス分布の裾は無限に続くため、乱数シードを設定したサンプルがターゲット内に収まることを確認します。
- %%sphere%%: 点は、半径が
  %%sqrt(delta_vx^2 + delta_vy^2 + delta_vz^2)%% の球の内部全体で一様に分布します。広がりを (1, 2, 2) mm とすると、
  楕円体の 3 本の軸ではなく、半径 3 mm の球になります。各座標軸への射影分布は放物線状で、動径の累積分布関数（CDF）は %%(r/R)^3%% です。

{% assign vertex_cases = cases | where: "group", "Vertices" %}
{% for case in vertex_cases %}
### {{ case.title }}

{{ case.expected }}

[{{ case.name }}.yaml の全文]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>粒子の設定</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.title }} の {{ case.view_events }} イベント。{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## 角度のケース

角度のカードでは、頂点をターゲットの中心 (0, 0, 0) mm に固定します。%%randomThetaModel%% は %%uniform%%、
%%gaussian%%、%%cosine%% をサポートします。
%%uniform%% では %%delta_theta%% は半幅、%%gaussian%% では標準偏差です。
%%cosine%% モデルは、theta +/- delta_theta の範囲で cos(theta) について一様となり、
sin(theta) に比例する確率密度を与えます。ただし、角度は [0, 180] 度に制限されます。
theta スメアリングのカードでは、%%delta_theta: 20*deg%% と公称値 theta = 2 度を使用します。一様サンプリングの範囲は
[-18, 22] 度です。ガウスサンプリングは平均 2 度、標準偏差 20 度です。負の theta は
横方向の運動量を反転させます。再構成される極角は非負となり、方位角は 180 度ずれます。
コサインサンプリングは物理的な極角の範囲に制限されるため、その範囲は [0, 22] 度です。
phi は常に半幅 %%delta_phi%% の一様サンプリングを使用します。%%randomPhiModel%% はありません。

運動量 p に対して、期待される各成分は次のとおりです。

```text
px = p sin(theta) cos(phi)
py = p sin(theta) sin(phi)
pz = p cos(theta)
```

theta と phi を固定するカードでは、それぞれを 3 度と 45 度に設定し、運動量のヒストグラムを 3 つだけ表示します。
一様分布、ガウス分布、コサイン分布による theta サンプリングでは、2D プロットの縦軸に %%px%%、横軸に %%pz%% を表示します。
コサイン分布による theta サンプリングでは、%%pz%% 分布も一様になります。theta を固定して phi に広がりを持たせると、
%%px%%/%%py%% 射影上に円弧を描きます。角度の折り返しを扱うケースでは、運動量に不連続を生じることなく 360 度をまたぎます。
生成粒子バンク内の角度はラジアン単位で保存されます。ステアリングカードでは度単位を明示します。

{% assign angular_cases = cases | where: "group", "Angles" %}
{% for case in angular_cases %}
### {{ case.title }}

{{ case.expected }}

[{{ case.name }}.yaml の全文]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>粒子の設定</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.title }} の {{ case.view_events }} イベント。{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## 検証と再現

ビルド設定済みの GEMC ソースツリーから、11 個すべてのチェックを実行します。

```shell
meson test -C build --suite generator_manipulations --print-errorlogs
```

これらのチェックでは、すべての頂点がターゲット内にあり、粒子生成 1 回につきターゲットヒットが 1 つあることを確認します。
イベント ID と頂点を照合し、運動量成分を比較し、360 度を法として theta と phi を再構成し、期待される
確率分布を検証します。
XY のチェックでは、横方向のサンプル間に相関がないことも検証します。テストでは、一時ディレクトリ内にジオメトリと
出力を新たに生成するため、各ケースは単独でも実行できます。

ウェブサイトのリポジトリからこのページの画像と粒子設定を再生成するには、次を実行します。

```shell
python3 scripts/generate_example_assets.py generator_manipulations
```

必要なローカル環境については、ウェブサイトの[アセットガイド]({{ site.baseurl }}/assets/assets.md)に記載されています。
[内部ジェネレータガイド]({{ site.baseurl }}/documentation/generator/internal)も参照してください。
