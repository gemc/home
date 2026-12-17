---
layout: default
permalink: /
---

{% include gemc-logo.svg %}

<br/>

## Making Geant4 simulations more accessible


**GEMC** facilitates the use of the [Geant4](https://geant4.web.cern.ch) Toolkit to study 
the interactions of particles and radiation with matter. 
It enables the design of simple to complex setups in an intuitive way, with accessibility to 
CAD imports, advanced interactive graphical interface, built-in dosimeters, particle counters, 
customizable digitization and magnetic fields, ASCII, CSV, JSON, and ROOT output.

Users describe their geometry in Python, specify the particles to be generated, 
and select quantities to record for analysis.  
The simulation itself is then performed by compiled C++ code using the Geant4 toolkit.



<br/>

## How it works

Geant4 objects and methods are abstracted to quantities that feel natural. 
For example, the following 10 lines of code are all that's needed to build a 5cm cube made of body fat 
and measure the radiation dose in it.

```python
detector = GVolume("FatTissue22")
detector.mother = "root"
detector.description = "Body Fat Dosimeter 22"  # this could the 22nd item of an array of volumes
detector.make_box(2.5, 2.5, 2.5, "cm")          # if not specified, units is mm
detector.material = "G4_ADIPOSE_TISSUE_ICRP"    # Use the NIST material database
detector.color = "FAFAD2"                       # RRGGBB colors. Optional 7th number for opacity
detector.set_position(0, 0, 10)                 # move it to z=10 mm

detector.digitization = "dosimeter"             # assign built-in dosimeter digitization to this volume
detector.set_identifier("airdos", 22)           # in the output, the identifier will be 'airdos', this volume #22
detector.publish(cfg)
```


With those definitions, GEMC handle the following tasks behind the scene:


| Algorithm                            | How it works in Geant4                                                                                 |
|--------------------------------------|--------------------------------------------------------------------------------------------------------|
| Builds and places the cube           | `DetectorConstruction::Construct()` creates the material and the solid, logical, and physical volumes. |
| Defines the sensitive dosimeter      | `GSensitiveDetector` instantiated, inherits from `G4VSensitiveDetector`.                               |
| Attaches the sensitivity to the cube | `ConstructSDandField()` assigns it to the logical volume.                                              |
| Define the hit content               | `GHit` instantiated, inherit from `G4VHit`.                                                            |
| Records energy deposits              | `ProcessHits()` creates and fill `GHit` objects.                                                       |
| Calculates the dose                  | `Event` and `Run` Actions combine contributions from all threads.                                      |
| Saves the results                    | The selected output plugin writes the detector ID, deposited energy and dose.                          |
{: .zebra}


[Try an example in your browser](#try-gemc-in-your-browser) ·
[Getting started](/home/documentation/quickstart/) · [Explore the examples](/home/examples/)
[Explore the dosimeter output](/home/documentation/sensitivity/dosimeter/)

<br/>


## Areas of application

- **Radiation and medicine.** Example:  [Measuring radiation absorbed by an organ](/home/examples/basic/cad)
- **Space and shielding.** 
- **Particle detectors** Example: [A Simple Flux Detector](/home/examples/basic/simple_flux)?
- **Optics.** Example:[Cherenkov Light](/home/examples/optical/cherenkov)?
- **Magnetic fields.** Example: [A simple Dipole](/home/examples/fields/dipole)
- **Teaching.** 

<br/>

## Try GEMC in your browser

**No installation required.** Select a badge to open a Jupyter notebook. Run the simulation, change the
geometry or beam, and see how the results change.

{% assign visible_examples = site.data.examples | where: "display", true %}

<table class="zebra compact-table">
  <tbody>
    {% for example in visible_examples %}
    <tr>
      <td>
        <a href="{{ example.binder }}" target="_blank" rel="noopener noreferrer">
          <img src="{{ example.badge }}" alt="{{ example.title }}">
        </a>
      </td>
      <td>{{ example.task | default: example.header }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>


<br/>

## Explore simulations in 3D

Rotate each model to inspect it from different angles. Select its title to open the example.
The CLAS12 models show individual detectors from a working particle physics experiment.

{% assign gallery_examples = site.data.examples | where: "gallery", true %}

<div class="gallery-grid">
  {% for example in gallery_examples %}
    <article class="gallery-card">
      <h3 class="gallery-card-title">
        <a href="{{ example.link }}">
          {{ example.task | default: example.gallery_title | default: example.title }}
        </a>
      </h3>
      <iframe src="/home/assets/vtkjs-viewer.html?fileURL={{ example.vtksz }}"
        title="Interactive VTK.js view of {{ example.title }}"
        loading="lazy"></iframe>
      {% if example.header %}
        <p class="gallery-card-desc meta">{{ example.header }}</p>
      {% endif %}
    </article>
  {% endfor %}
</div>

<br/><br/>

## Write Code, Visualize geometry, simulate it with Geant4, Analyze results

The following clip shows the code used in the [Simple Flux Detector](/home/examples/basic/simple_flux).
When it is run, the `pyVista` provides immediate visualization feedback. The geometry is then run through Geant4 with GEMC.
Hits are collected and analyzed. 

See also [quickstart](/home/documentation/quickstart/) to set up a methane gas target and count particles
that pass through a detector behind it.

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

This excerpt from the setup shows how to place a thin plane downstream of the target.
GEMC records a %%flux%% hit each time a particle crosses the plane.

```python
# Place a thin scoring plane downstream of the target.
flux_z = 50
flux_dx = 1
flux_dim = world_size * 0.8

# Define the plane as an air box inside the world volume.
gvolume = GVolume("FluxPlane")
gvolume.mother = "root"
gvolume.description = "Flux Scoring Plane"
gvolume.make_box(flux_dim * 0.5, flux_dim * 0.5, flux_dx * 0.5)
gvolume.material = "G4_AIR"
gvolume.color = "FAFAD2"
gvolume.set_position(0, 0, flux_z)

# Turn the volume into a GEMC flux detector and tag its output column.
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
gvolume.publish(cfg)
```

<br/><br/>

## The GEMC workflow

Describe your experiment once and change it as often as you like without recompiling any code.
GEMC stores the geometry and materials in an ASCII or SQLite database, separate from the simulation engine.
You can reuse the same model with a different beam or change one component while keeping the rest fixed.

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC saves results in ASCII, CSV, JSON, or ROOT format. Use `gemc-analyzer` to plot data from CSV or ROOT files.

For advanced applications, you can extend GEMC with C++ plugins for detector response, electronics emulation,
magnetic fields, particle sources, and output formats.

<br/><br/>

## Geometry Variations and Runs

Different version of the same base geometry can be tagged using a string (%%variation%%) or integer (%%run%%).
These can be used run GEMC on various configurations, or record the time evolution of the geometry. 
For example, in CLAS12 we had `rga_fall2018`, `rgm_summer2022` etc to select an experiment 
configuration. The %%run%% was used to select the proper calibration constants.

{% include figure.html
src="/assets/images/clas12v.gif"
alt="Two target positions inside the CLAS12 Central Detector"
caption="The target moves while the rest of the CLAS12 Central Detector stays in place."
%}

<br/><br/>

## Latest News

<div class="news-feed news-feed--compact news-feed--homepage">
  {% assign shown_posts = 0 %}

{% for post in site.posts %}
{% assign show_post = false %}
{% if post.categories contains "news" %}
{% assign show_post = true %}
{% elsif post.categories contains "release" %}
{% assign show_post = true %}
{% elsif post.categories contains "roadmap" %}
{% assign show_post = true %}
{% endif %}

    {% if show_post %}
      {% include news-card.html post=post compact=true %}
      {% assign shown_posts = shown_posts | plus: 1 %}
    {% endif %}

    {% if shown_posts == 3 %}
      {% break %}
    {% endif %}

{% endfor %}
</div>

<p class="news-links">
  <a href="{{ "/news/" | relative_url }}">All news</a>
  ·
  <a href="{{ "/feed.xml" | relative_url }}">RSS Feed</a>
</p>

<br/><br/>

## Citing GEMC

Please make sure to cite the following paper if you use GEMC:

> M. Ungaro and the CLAS Collaboration, "The CLAS12 Geant4 simulation," *Nuclear Instruments and
> Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated
> Equipment* **959**, 163422 (2020). <https://doi.org/10.1016/j.nima.2020.163422>

BibTeX:

```bibtex
@article{UNGARO2020163422,
  title = {The CLAS12 Geant4 simulation},
  journal = {Nuclear Instruments and Methods in Physics Research Section A: Accelerators,
             Spectrometers, Detectors and Associated Equipment},
  volume = {959},
  pages = {163422},
  year = {2020},
  issn = {0168-9002},
  doi = {https://doi.org/10.1016/j.nima.2020.163422},
  url = {https://www.sciencedirect.com/science/article/pii/S0168900220300279},
  author = {M. Ungaro and {CLAS Collaboration}},
  keywords = {Geant4, GEMC, Simulation, Software, Database, Monte Carlo, CAD, STL, GDML, MYSQL, C++}
}
```

Bibitem:

```latex
\bibitem{UNGARO2020163422}
M. Ungaro and the CLAS Collaboration,
\newblock The CLAS12 Geant4 simulation.
\newblock Nuclear Instruments and Methods in Physics Research Section A \textbf{959}, 163422 (2020).
\newblock \doi{10.1016/j.nima.2020.163422}
```

<br/><br/>

## Source Code and License

The [GEMC source code](https://github.com/gemc/src) is licensed under the
[Apache License, Version 2.0](/home/license/); see [NOTICE](/home/license/#notice) for attribution and
third-party acknowledgments. The software also depends on separately licensed third-party components,
including Geant4, CLHEP, Qt, ROOT, SQLite, and Assimp.

<br/><br/>

<hr/>

## A personal note from Maurizio Ungaro

While working on the CLAS12 design upgrade, I had the privilege of working with an extraordinary group of
physicists. Each of them knew how to design, prototype, build, test and install complex detectors using 
the latest technologies.
I still remember meetings where ideas where sketched on paper, and after build and installation 
I could recognize and admire those pencil strokes in the experimental hall.

I wanted these scientists to be involved directly with the Geant4 simulations because they were the ones 
with first-hand knowledge of the geometry and detector response. I wanted to enable them to build a volume,
try a shift or a different material, without first having to learn Geant4 or C++.

That’s why I started GEMC. I hope it helps you to develop your project and answer your questions, whatever your field.

If you’re using GEMC in your research or teaching, I’d love to hear what you’re working on.
If something is unclear or an example would help, please [write to me](mailto:{{ site.email }}).
You can also [report an issue](https://github.com/gemc/src/issues).
