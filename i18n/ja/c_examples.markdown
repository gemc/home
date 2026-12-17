---
layout: default
title: "例"
permalink: /examples/
lang: ja
human_reviewed: false
---

## インストール済みのサンプルをコピーする

`gemc-example` ヘルパーは、GEMC をソースからインストールした場合にも、バイナリ配布版にも付属しています。
このヘルパーは、GEMC のインストール先からサンプルを
カレントディレクトリにコピーします。利用可能なサンプルの一覧を表示するには、
`gemc-example --list` を使用してください。

```shell
gemc-example basic/b1
cd b1
./b1.py
gemc b1.yaml -n=10
```

<br/>


{% include examples-gallery.html data=site.data.examples exclude_title="Quickstart" %}
