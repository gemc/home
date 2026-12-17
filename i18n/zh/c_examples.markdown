---
layout: default
title: "示例"
permalink: /examples/
lang: zh
human_reviewed: false
---

## 复制已安装的示例

`gemc-example` 辅助工具随 GEMC 源码安装和二进制发行版一起提供。
它会将一个示例从你的 GEMC 安装目录复制到当前目录。使用 `gemc-example --list` 可以
查看可用的示例。

```shell
gemc-example basic/b1
cd b1
./b1.py
gemc b1.yaml -n=10
```

<br/>


{% include examples-gallery.html data=site.data.examples exclude_title="Quickstart" %}
