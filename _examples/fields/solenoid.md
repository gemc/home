---
layout: default
title: "Solenoid ASCII Field Map"
---

# Solenoid ASCII Field Map Example
<hr style="height:4px;border:0;background:#4a90e2;">

How does the magnetic field vary along a solenoid?

Explore a small cylindrical field map loaded with the `asciimap` plugin.
The default setup displays field lines without generating particles.

{% assign example = site.data.examples | where: "title", "Solenoid ASCII Field Map" | first %}

<br/>

## Quickstart

Copy the example to your current directory, build the geometry database, and open the field display:

```shell
gemc-example fields/solenoid
cd solenoid
./solenoid.py
gemc solenoid.yaml -gui
```

<br/>

## Geometry

The geometry is defined in `solenoid.py`. The world volume %%root%% contains one transparent tube,
%%solenoid_field_tube%%, with its %%mfield%% property set to %%solenoid%%.

<br/>

## Field Definition

The YAML file loads `solenoid_map.txt` as a cylindrical-z ASCII map:

```yaml
gfields:
  - name: solenoid
    type: asciimap
    symmetry: cylindrical-z
    map: solenoid_map.txt
    field_unit: T
    interpolation: linear
    coordinate1: "transverse,   4, 0*m, 3*m"
    coordinate2: "longitudinal, 7, -3*m, 3*m"
```

The first two map columns are %%transverse%% and %%longitudinal%%. The next two columns are the
transverse and longitudinal field components in tesla.

<br/>

## Field Display

{% include figure.html
src="/assets/images/examples/solenoid/gemc_view.png"
caption="Solenoid ASCII-map display: a transparent tube with field lines from a cylindrical map."
%}

<br/>

## Usage

The file `solenoid.yaml` sets `n: 0`, so no `/run/beamOn` is needed for this display scene. Add
`-fieldAt` to inspect the configured field at a point:

```shell
gemc solenoid.yaml -fieldAt="1*m 0*m 0*m"
```

## Things to try

- Measure the field at the example point and again at the same radius with z set to 1 m.
- Check a point halfway between two map entries. How does the interpolated value compare with its neighbors?
