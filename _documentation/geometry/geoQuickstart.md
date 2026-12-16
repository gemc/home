---
layout: default
title: Geometry Quickstart
order: 5
description: solid type builder and volume constructor
---

# Build a geometry in Python

Start with a shape that represents one part of your experiment. For example, you can use a box for
a detector, give it a material and place it behind a target.

To get a geometry script, [create one from a template](/home/documentation/quickstart/#create-a-system).
You can also [import a CAD mesh](/home/documentation/geometry/cad_imports) or use GDML geometry.

## Create a box

Generate a Python function for a box with half-lengths of 30, 40 and 50 cm.
The full dimensions are 60 × 80 × 100 cm. Choose a world large enough to contain the box.

```shell
gemc-system-template -gv G4Box -gvp '30 40 50 cm' -silent
```

Here is the function with a descriptive name for the volume.

```python
from pygemc import GVolume

def build_test(configuration):
    gvolume = GVolume("air_box")
    gvolume.make_box(30, 40, 50, "cm")
    gvolume.material = "G4_AIR"
    gvolume.publish(configuration)
```

Add the function to `geometry.py` and call `build_test(configuration)` from your geometry builder.
Check that the box fits and does not overlap other parts. By default, GEMC places it at the center
of the world volume, %%root%%.

Omit `-silent` to see optional settings for placement, rotation, color and detector response.
To choose another shape, run `gemc-system-template -sl` or
[browse the available solids](/home/documentation/geometry/solidTypes).

The recording shows how to add a box to the %%build_target%% function in a system named %%forward%%.

<script async id="asciicast-sgKptHkpOxagaaQPkBsE7jkwB" src="https://asciinema.org/a/sgKptHkpOxagaaQPkBsE7jkwB.js" data-autoplay="true" data-loop="true"></script>

See the [volume properties](/home/documentation/geometry/geometry_building) to change a part’s material,
position or rotation.

## Import a CAD model

If you have a STEP assembly, convert it to STL or PLY meshes first. The
[CAD guide](/home/documentation/geometry/cad_imports) explains how to prepare each mesh and place it
in your geometry.
