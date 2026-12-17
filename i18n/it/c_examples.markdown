---
layout: default
title: "Esempi"
permalink: /examples/
lang: it
human_reviewed: false
---

## Copiare un esempio installato

L'utility `gemc-example` è inclusa nelle installazioni da sorgente e nelle distribuzioni binarie di GEMC.
Copia un esempio dalla tua installazione di GEMC nella
directory corrente. Usa `gemc-example --list` per
vedere gli esempi disponibili.

```shell
gemc-example basic/b1
cd b1
./b1.py
gemc b1.yaml -n=10
```

<br/>


{% include examples-gallery.html data=site.data.examples exclude_title="Quickstart" %}
