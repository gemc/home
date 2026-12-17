---
layout: default
title: "Exemples"
permalink: /examples/
lang: fr
human_reviewed: false
---

## Copier un exemple installé

L'utilitaire `gemc-example` est fourni avec les installations de GEMC à partir des sources et avec les
distributions binaires. Il copie un exemple depuis votre installation de GEMC dans le répertoire courant.
Utilisez `gemc-example --list` pour afficher la liste des exemples disponibles.

```shell
gemc-example basic/b1
cd b1
./b1.py
gemc b1.yaml -n=10
```

<br/>


{% include examples-gallery.html data=site.data.examples exclude_title="Quickstart" %}
