---
layout: default
title: Documentation
permalink: /documentation/
---

<!-- Upcoming with the next release -->

## What would you like to do?

- [Run my first simulation](/home/documentation/quickstart/) or [install GEMC](/home/installation/)
- [Build a geometry](/home/documentation/geometry/geoQuickstart) or
  [import a CAD model](/home/documentation/geometry/cad_imports)
- [Define a material](/home/documentation/materials/materials)
- [Choose a particle source](/home/documentation/generator/internal)
- [Calculate absorbed dose](/home/documentation/sensitivity/dosimeter/)
- [Record particles crossing a surface](/home/documentation/sensitivity/flux)
- [View particle trajectories](/home/documentation/gui/gui_quickstart/)
- [Save simulation results](/home/documentation/output/)
- [Analyze my results in Python](/home/documentation/api/analyzer)

GEMC handles the programming details of running Geant4. You still choose the
[physics models](/home/documentation/physics/physics) and decide how to check your results.
Where possible, compare your simulation with measurements or a calculation you trust.

## Reference by topic

{% include directory.html data=site.data.documentation columns=5 section_breaks=4 link_target="_self" %}
