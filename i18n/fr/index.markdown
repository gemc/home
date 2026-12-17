---
layout: default
permalink: /
lang: fr
human_reviewed: false
---

{% include gemc-logo.svg %}

<br/>

## Rendre les simulations Geant4 plus accessibles


**GEMC** facilite l'utilisation de la boîte à outils [Geant4](https://geant4.web.cern.ch) pour étudier
les interactions des particules et des rayonnements avec la matière.
Il permet de concevoir de manière intuitive des dispositifs expérimentaux, des plus simples aux plus complexes.
Il propose l'importation de modèles de CAO, une interface graphique interactive avancée, des dosimètres
intégrés, des compteurs de particules, une numérisation et des champs magnétiques personnalisables,
ainsi que des sorties aux formats ASCII, CSV, JSON et ROOT.

Les utilisateurs décrivent leur géométrie en Python, précisent les particules à générer
et sélectionnent les grandeurs à enregistrer pour l'analyse.  
La simulation elle-même est ensuite effectuée par du code C++ compilé qui utilise la boîte à outils Geant4.



<br/>

## Principe de fonctionnement

GEMC permet de manipuler les objets et les méthodes de Geant4 au moyen de grandeurs intuitives.
Par exemple, les 10 lignes de code suivantes suffisent à construire un cube de tissu adipeux de 5 cm de côté
et à y mesurer la dose de rayonnement absorbée.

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


À partir de ces définitions, GEMC effectue automatiquement les opérations suivantes :


| Algorithme                           | Fonctionnement dans Geant4 |
|--------------------------------------|----------------------------|
| Construction et positionnement du cube | `DetectorConstruction::Construct()` crée le matériau, le solide, le volume logique et le volume physique. |
| Définition du dosimètre comme détecteur sensible | Une instance de `GSensitiveDetector`, classe dérivée de `G4VSensitiveDetector`, est créée. |
| Association du détecteur sensible au cube | `ConstructSDandField()` l'affecte au volume logique. |
| Définition du contenu d'un hit       | Une instance de `GHit`, classe dérivée de `G4VHit`, est créée. |
| Enregistrement des dépôts d'énergie  | `ProcessHits()` crée et renseigne les objets `GHit`. |
| Calcul de la dose                    | Les actions `Event` et `Run` combinent les contributions de tous les fils d'exécution. |
| Enregistrement des résultats         | Le module de sortie sélectionné écrit l'identifiant du détecteur, l'énergie déposée et la dose. |
{: .zebra}


[Essayez un exemple dans votre navigateur](#try-gemc-in-your-browser) ·
[Premiers pas](/home/documentation/quickstart/) · [Parcourez les exemples](/home/examples/)
[Explorez les données de sortie du dosimètre](/home/documentation/sensitivity/dosimeter/)

<br/>


## Domaines d'application

- **Rayonnements et médecine.** Exemple : [Mesure de la dose absorbée par un organe](/home/examples/basic/cad)
- **Espace et blindage.**
- **Détecteurs de particules.** Exemple : [Un détecteur de flux simple](/home/examples/basic/simple_flux) ?
- **Optique.** Exemple : [Lumière Tcherenkov](/home/examples/optical/cherenkov) ?
- **Champs magnétiques.** Exemple : [Un dipôle simple](/home/examples/fields/dipole)
- **Enseignement.**

<br/>

## Essayez GEMC dans votre navigateur

**Aucune installation requise.** Sélectionnez un badge pour ouvrir un notebook Jupyter. Lancez la simulation,
modifiez la géométrie ou le faisceau et observez l'évolution des résultats.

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

## Explorez les simulations en 3D

Faites pivoter chaque modèle pour l'examiner sous différents angles. Sélectionnez son titre pour ouvrir l'exemple.
Les modèles de CLAS12 présentent individuellement les détecteurs d'une expérience de physique des particules
en cours.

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

## Écrivez du code, visualisez la géométrie, lancez la simulation avec Geant4 et analysez les résultats

La vidéo suivante montre le code utilisé dans l'exemple du
[détecteur de flux simple](/home/examples/basic/simple_flux).
À l'exécution du code, `pyVista` permet de visualiser immédiatement la géométrie. GEMC lance ensuite
la simulation de cette géométrie avec Geant4.
Les hits sont recueillis et analysés.

Consultez également le guide [Premiers pas](/home/documentation/quickstart/) pour mettre en place une cible
de méthane gazeux et compter les particules qui traversent un détecteur situé en aval de la cible.

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

Cet extrait du code de configuration montre comment placer un plan mince en aval de la cible.
GEMC enregistre un hit de type %%flux%% chaque fois qu'une particule traverse le plan.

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

## Le flux de travail de GEMC

Décrivez votre expérience une seule fois et modifiez-la aussi souvent que vous le souhaitez sans avoir
à recompiler le code.
GEMC stocke la géométrie et les matériaux dans une base de données ASCII ou SQLite, indépendante du moteur
de simulation.
Vous pouvez réutiliser le même modèle avec un faisceau différent ou modifier un composant sans toucher
au reste de la configuration.

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC enregistre les résultats au format ASCII, CSV, JSON ou ROOT. Utilisez `gemc-analyzer` pour représenter
graphiquement les données issues de fichiers CSV ou ROOT.

Pour les applications avancées, vous pouvez étendre les fonctionnalités de GEMC à l'aide de modules C++
pour la réponse des détecteurs, l'émulation de l'électronique, les champs magnétiques, les sources de
particules et les formats de sortie.

<br/><br/>

## Variantes de géométrie et runs

Les différentes versions d'une même géométrie de base peuvent être identifiées par une chaîne de caractères
(%%variation%%) ou un entier (%%run%%).
Ces identifiants permettent d'exécuter GEMC avec différentes configurations ou de consigner l'évolution
de la géométrie au fil du temps.
Par exemple, dans CLAS12, nous utilisions `rga_fall2018`, `rgm_summer2022`, etc. pour sélectionner une
configuration expérimentale. Le numéro de run (%%run%%) servait à sélectionner les constantes d'étalonnage
appropriées.

{% include figure.html
src="/assets/images/clas12v.gif"
alt="Two target positions inside the CLAS12 Central Detector"
caption="The target moves while the rest of the CLAS12 Central Detector stays in place."
%}

<br/><br/>

## Dernières actualités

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
  <a href="{{ "/news/" | relative_url }}">Toutes les actualités</a>
  ·
  <a href="{{ "/feed.xml" | relative_url }}">Flux RSS</a>
</p>

<br/><br/>

## Citer GEMC

Si vous utilisez GEMC, veillez à citer l'article suivant :

> M. Ungaro et la collaboration CLAS, « The CLAS12 Geant4 simulation », *Nuclear Instruments and
> Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated
> Equipment* **959**, 163422 (2020). <https://doi.org/10.1016/j.nima.2020.163422>

BibTeX :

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

Bibitem :

```latex
\bibitem{UNGARO2020163422}
M. Ungaro and the CLAS Collaboration,
\newblock The CLAS12 Geant4 simulation.
\newblock Nuclear Instruments and Methods in Physics Research Section A \textbf{959}, 163422 (2020).
\newblock \doi{10.1016/j.nima.2020.163422}
```

<br/><br/>

## Code source et licence

Le [code source de GEMC](https://github.com/gemc/src) est distribué sous la
[licence Apache, version 2.0](/home/license/). Consultez [NOTICE](/home/license/#notice) pour les mentions
d'attribution et les remerciements aux tiers. Le logiciel dépend également de composants tiers distribués
sous des licences distinctes, notamment Geant4, CLHEP, Qt, ROOT, SQLite et Assimp.

<br/><br/>

<hr/>

## Un mot personnel de Maurizio Ungaro

En travaillant à la conception de la version modernisée de CLAS12, j'ai eu le privilège de collaborer avec
un groupe extraordinaire de physiciens. Chacun d'eux savait concevoir des détecteurs complexes, en réaliser
des prototypes, les construire, les tester et les installer en faisant appel aux technologies les plus récentes.
Je me souviens encore de ces réunions où nous esquissions nos idées sur le papier. Une fois les détecteurs
construits et installés, je pouvais retrouver et admirer ces mêmes traits de crayon dans le hall expérimental.

Je tenais à ce que ces scientifiques participent directement aux simulations Geant4, car ils connaissaient
de première main la géométrie et la réponse des détecteurs. Je voulais leur permettre de créer un volume,
d'essayer de le déplacer ou de changer de matériau sans avoir à apprendre au préalable à utiliser Geant4
ou à programmer en C++.

C'est ainsi qu'est né GEMC. J'espère qu'il vous aidera à développer votre projet et à répondre à vos
questions, quel que soit votre domaine.

Si vous utilisez GEMC dans vos recherches ou votre enseignement, j'aimerais beaucoup savoir sur quoi vous
travaillez.
Si un point manque de clarté ou si un exemple vous serait utile, n'hésitez pas à
[m'écrire](mailto:{{ site.email }}).
Vous pouvez également [signaler un problème](https://github.com/gemc/src/issues).
