---
layout: default
title: "ドキュメント"
permalink: /documentation/
lang: ja
human_reviewed: false
---

<!-- Upcoming with the next release -->

## 何をしたいですか？

- [初めてのシミュレーションを実行する](/home/documentation/quickstart/)、または [GEMC をインストールする](/home/installation/)
- [ジオメトリを構築する](/home/documentation/geometry/geoQuickstart)、または
  [CAD モデルをインポートする](/home/documentation/geometry/cad_imports)
- [材料を定義する](/home/documentation/materials/materials)
- [粒子源を選択する](/home/documentation/generator/internal)
- [吸収線量を計算する](/home/documentation/sensitivity/dosimeter/)
- [面を通過する粒子を記録する](/home/documentation/sensitivity/flux)
- [粒子の軌跡を表示する](/home/documentation/gui/gui_quickstart/)
- [シミュレーション結果を保存する](/home/documentation/output/)
- [Python で結果を解析する](/home/documentation/api/analyzer)

GEMC は Geant4 の実行に必要なプログラミングの細部を処理します。ただし、
[物理モデル](/home/documentation/physics/physics) の選択や結果の検証方法の決定は、利用者自身が行います。
可能な限り、シミュレーション結果を測定値や信頼できる計算結果と比較してください。

## トピック別リファレンス

{% include directory.html data=site.data.documentation columns=5 section_breaks=4 link_target="_self" %}
