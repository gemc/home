---
layout: default
title: "Dipole Field"
---

# Dipole Field Example
<hr style="height:4px;border:0;background:#4a90e2;">

Which way does the magnetic field point inside a dipole?

Inspect an ideal transverse field defined with `gmultipoles`.
The default setup displays field lines without generating particles.

{% assign example = site.data.examples | where: "title", "Dipole Field" | first %}

<br/>

## Quickstart

Copy the example to your current directory, build the geometry database, and open the field display:

```shell
gemc-example fields/dipole
cd dipole
./dipole.py
gemc dipole.yaml -gui
```

<br/>

## Geometry

The geometry is defined in `dipole.py`. The world volume %%root%% contains one transparent box,
%%dipole_field_box%%, with its %%mfield%% property set to %%dipole%%.

<br/>

## Field Definition

The YAML file defines a 2 T dipole rolled by 30 degrees about the z axis:

```yaml
gmultipoles:
  - name: dipole
    pole_number: 2
    strength: 2
    rotaxis: z
    rotation_angle: "30*deg"
```

The display options request 80 field lines and auxiliary geometry edges:

```yaml
show_field_lines: 80
show_auxiliary_edges: true
```

<br/>

## Field Display

{% include figure.html
src="/assets/images/examples/dipole/gemc_view.png"
caption="Dipole field display: a transparent field box with ideal transverse field lines."
%}

<br/>

## Usage

The file `dipole.yaml` sets `n: 0`, so no `/run/beamOn` is needed for this display scene. Add
`-fieldAt` to inspect the configured field at a point:

```shell
gemc dipole.yaml -fieldAt="0*cm 0*cm 0*cm"
```

## Things to try

- Use `-fieldAt` at the center of the box. Which component is largest?
- Compare the direction with the longitudinal field in the [constant field
  example](/home/examples/fields/constant).
