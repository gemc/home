---
layout: default
title: "Generator manipulations"
permalink: /examples/basic/generator_manipulations.html
lang: ja
human_reviewed: false
---

# ジェネレータの操作
<hr style="height:4px;border:0;background:#4a90e2;">

粒子をターゲット上に分布させたり、その方向を変化させたりするにはどうすればよいでしょうか？

これらの例では GEMC 0.5 以降を使用してください。
実行ファイルと Python 環境については[インストールガイド]({{ site.baseurl }}/installation/)を参照してください。

11 個の独立したステアリングカードが、頂点のスメアリング、固定角度、および角度サンプリングをそれぞれ分離して扱います。
各カードは、ターゲットイベントを表すために、同一の小さなチューブ状ターゲット内に 1 GeV の geantino を 1 個生成します。
以下のプロットは新規のシミュレーションから得られたものです:
カードごとに 5,000 回のスロー、プロット前に生成粒子の記録と照合しています。各ケースには、
100 イベントについての独自の GEMC ビューも含まれています。

{% assign source = "https://github.com/gemc/src/tree/main/examples/basic/generator_manipulations" %}
{% assign source_files = source | replace: "/tree/", "/blob/" %}
{% assign cases = site.data.generator_cases %}

[ソース例を参照]({{ source }})。ジオメトリ、完全な YAML カード、自動チェックが含まれます。

## クイックスタート

GEMC インストールから例をコピーし、その ASCII ジオメトリを生成します:

```shell
gemc-example basic/generator_manipulations
cd generator_manipulations
python generator_manipulations.py -f ascii
gemc uniform_z.yaml -gui
```

GUI の beam-on コントロールでイベントを生成し、次に Analyzer を開きます。XY スメアリングカードは 1 つの 2D
Y-対-X プロットを準備します。Z スメアリングと固定角度は 3 つのヒストグラムを準備します。その他のカードは 4 つのプロットを準備します。
すべてのカードは、beam-on 呼び出しをまたいだ累積を有効にします。GUI Analyzer には Qt Charts が必要です。
いずれのカードも %%-gui%% を付けずに実行すると、代わりにシード付きの 5,000 イベントの CSV サンプルが生成されます:

```shell
gemc uniform_z.yaml
```

各カードには独自の出力プレフィックスがあります。たとえば %%uniform_z%% は、ターゲットがスローされた頂点を
正確に記録していることを確認するために使用される、生成情報と真情報の CSV ストリームを生成します。

## ジオメトリと記録される量

真空のワールドには液体水素のチューブが 1 本含まれており、原点を中心に、半径 25 mm、全長
40 mm で、トラジェクトリが透けて見えるように不透明度 20% で表示されます。
その %%flux%% 感度は、内部で発生した粒子を記録します。スメアリングは、ターゲットイベントの生成頂点を
表します。
Geantino は散乱せず、二次粒子も生成しません。%%recordZeroEdep: true%% により、それらのターゲットヒットが保持されます。
これにより、これらの構成では、スローされた粒子 1 個につき 1 ヒットが得られます。

{% include figure.html
src="/assets/images/examples/generator_manipulations/gemc_view.png"
alt="透明な円筒状ターゲット内のスメアされた頂点から発生する geantino"
caption="uniform-Z カードによる 100 イベントを含む共有チューブターゲット。GEMC によるレンダリング。"
%}

{% assign vtk = "/assets/images/examples/generator_manipulations/generator_manipulations.vtksz" %}
<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ vtk }}"
  title="チューブターゲットのインタラクティブビュー"
  width="100%" height="420" loading="lazy"
  style="border:1px solid #d0d7de;">
</iframe>

頂点プロットは、ターゲットの真情報から %%vx%%、%%vy%%、%%vz%% を mm 単位で使用します。これらは元の
トラック頂点です。一方、%%avgx%%、%%avgy%%、%%avgz%% の各フィールドは、ターゲット内部の位置を表します。
角度プロットは、保存された運動量成分 %%px%%、%%py%%、%%pz%% を MeV/c 単位で使用します。

ウェブサイトの図は、各カードの %%ganalysis%% ブロックで定義された変数とレイアウトを用いて、`pygemc` の
Analyzer プロット関数を使用しています。これらは GUI に表示されるのと同じデータフィールドのオフラインプロットです。ウェブサイトの
Z スメアリングの図は、両方の列にまたがる Z ヒストグラムの上に X と Y を配置します。固定角度の図は
3 つのヒストグラムを 1 行に並べます。GUI は、単一パネルまたは 4 スロットのレイアウトを使用します。

## 頂点のケース

スメアリングカードは、ずらした中心 (2, -3, 0) mm を使用し、公称位置にランダムなオフセットが
加えられることを示します。Z スメアリングは theta = 90 度を使用します。XY とスフィアのスメアリングは theta = 45 度を使用します。
すべての頂点スメアリングカードは phi = 90 度を使用します。
Uniform と Gaussian の XY は、両方の横方向座標を独立に変化させ、2D の Y-対-X
マップを表示します。別個の uniform-Z と Gaussian-Z のカードが、縦方向の広がりを分離します。

- %%uniform%%: ゼロでない各 %%delta_vx%%、%%delta_vy%%、%%delta_vz%% は、その中心周りの半値幅です。
- %%gaussian%%: 各 delta は標準偏差です。1 次元プロットのウィンドウは 5 シグマを表示しますが、
  これらの表示範囲は生成を切り詰めません。Gaussian Z は sigma = 3 mm を使用するため、ターゲットの半長には
  6 シグマ超が収まります。Gaussian の裾は無限に広がります。シード付きサンプルは収容性について検査されます。
- %%sphere%%: 点は半径
  %%sqrt(delta_vx^2 + delta_vy^2 + delta_vz^2)%% のスフィア全体にわたって一様です。広がり (1, 2, 2) mm は、
  3 つの楕円体軸ではなく半径 3 mm を与えます。座標への射影は放物線状であり、動径方向の CDF は %%(r/R)^3%% です。

{% assign vertex_cases = cases | where: "group", "Vertices" %}
{% for case in vertex_cases %}
### {{ case.title }}

{{ case.expected }}

[完全な {{ case.name }}.yaml]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>粒子設定</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.title }} の {{ case.view_events }} イベント。{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## 角度のケース

角度カードは、頂点をターゲット中心 (0, 0, 0) mm に固定します。%%randomThetaModel%% は %%uniform%%、
%%gaussian%%、%%cosine%% をサポートします。
%%uniform%% の場合、%%delta_theta%% は半値幅です。%%gaussian%% の場合は標準偏差です。
%%cosine%% モデルは、theta +/- delta_theta の範囲内で cos(theta) について一様であり、密度は
sin(theta) に比例し、[0, 180] 度に制限されます。
theta スメアリングカードは %%delta_theta: 20*deg%% と公称 theta = 2 度を使用します。Uniform サンプリングは
[-18, 22] 度にわたります。Gaussian サンプリングは平均 2 度、sigma 20 度です。負の theta は
横方向運動量を反転させます: 再構成される極角は非負であり、方位角は 180 度ずれます。
Cosine サンプリングは、そのドローが物理的な極角に制限されるため、[0, 22] 度にわたります。
Phi は常に半値幅 %%delta_phi%% で一様サンプリングを使用します。%%randomPhiModel%% は存在しません。

運動量 p について、期待される成分は次のとおりです:

```text
px = p sin(theta) cos(phi)
py = p sin(theta) sin(phi)
pz = p cos(theta)
```

固定 theta/phi カードは両方の角度をそれぞれ 3 度と 45 度に設定し、3 つの運動量ヒストグラムのみを表示します。
Uniform、Gaussian、cosine の theta は、2D プロットで %%px%% を縦軸、%%pz%% を横軸として表示します。cosine-theta のケースは、
平坦な %%pz%% 分布も与えます。phi に広がりを持たせた固定 theta は、%%px%%/%%py%% 射影において弧を描きます。
ラップアラウンドのケースは、運動量に不連続を生じることなく 360 度を越えます。
生成バンクの角度はラジアンで格納されます。ステアリングカードは明示的に度を使用します。

{% assign angular_cases = cases | where: "group", "Angles" %}
{% for case in angular_cases %}
### {{ case.title }}

{{ case.expected }}

[完全な {{ case.name }}.yaml]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>粒子設定</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.title }} の {{ case.view_events }} イベント。{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## 検証と再現

構成済みの GEMC ソースツリーから、11 個すべてのチェックを実行します:

```shell
meson test -C build --suite generator_manipulations --print-errorlogs
```

これらのチェックは、すべての頂点がターゲット内にあること、およびスローごとにターゲットヒットが 1 つあることを要求します。イベント ID と
頂点を照合し、運動量成分を比較し、theta と phi を 360 度を法として再構成し、期待される
確率分布を検定します。
XY チェックはさらに、横方向サンプルが無相関であることも検証します。テストは一時ディレクトリ内に新規のジオメトリと
出力を生成するため、各ケースは単独でも動作します。

このページの画像と粒子設定をウェブサイトリポジトリから再生成するには:

```shell
python3 scripts/generate_example_assets.py generator_manipulations
```

ウェブサイトの[アセットガイド]({{ site.baseurl }}/assets/assets.md)に、必要なローカル環境が記載されています。
[内部ジェネレータガイド]({{ site.baseurl }}/documentation/generator/internal)も参照してください。

## 試してみること

- ビーム軸に沿った開始位置の uniform 分布と Gaussian 分布を比較してみましょう。
- 開始点を固定したまま放出角度を変化させてみましょう。得られるトラックを比較しましょう。
