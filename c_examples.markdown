---
layout: default
title: Examples
permalink: /examples/
---

## Copy an installed example

The `gemc-example` helper ships with GEMC source installs and binary distributions. 
It copies an example from your GEMC installation into
the current directory. Use `gemc-example --list` to
see the available examples.

```shell
gemc-example basic/b1
cd b1
./b1.py
gemc b1.yaml -n=10
```

<br/>


{% include examples-gallery.html data=site.data.examples exclude_title="Quickstart" %}
