---
layout: default
permalink: /
lang: fr
human_reviewed: false
---

{% include gemc-logo.svg %}

<br/>

## Rendre les simulations Geant4 plus accessibles


**GEMC** simplifie l’utilisation de la boîte à outils [Geant4](https://geant4.web.cern.ch) pour étudier les
interactions des particules et des rayonnements avec la matière. Son architecture
est conçue pour gérer de manière intuitive des dispositifs expérimentaux complexes.

Les utilisateurs décrivent leur géométrie en Python, spécifient les particules à générer
et sélectionnent les grandeurs à enregistrer pour l’analyse.  
La simulation elle-même est ensuite exécutée par du code C++ compilé utilisant la boîte à outils Geant4.

[Essayez un exemple dans votre navigateur](#try-gemc-in-your-browser) ·
[Premiers pas](/home/documentation/quickstart/) · [Explorez les exemples](/home/examples/)


<br/>

## Principe de fonctionnement

Les 10 lignes de code suivantes permettent de mesurer la dose absorbée par un cube d’air de 5 cm de côté.

```python
detector = GVolume("AirDosimeter")
detector.mother = "root"
detector.description = "Dosimeter #22"
detector.make_box(2.5, 2.5, 2.5, "cm")  # Half the length of each side
detector.material = "G4_AIR"
detector.color = "FAFAD2"
detector.set_position(0, 0, 10, "mm")

detector.digitization = "dosimeter"
detector.set_identifier("dosimeter", 22)
detector.publish(cfg)
```


À partir de ces définitions, GEMC prend en charge les tâches suivantes :


| Ce que fait GEMC                      | Fonctionnement dans Geant4                                                                              |
|---------------------------------------|---------------------------------------------------------------------------------------------------------|
| Construit et positionne le cube       | `DetectorConstruction::Construct()` crée le matériau, le solide, le volume logique et le volume physique. |
| Définit un détecteur sensible         | `GSensitiveDetector` hérite de `G4VSensitiveDetector`.                                                  |
| Associe le détecteur au cube          | `ConstructSDandField()` l’affecte au volume logique.                                                    |
| Enregistre les dépôts d’énergie       | `ProcessHits()` met à jour un objet `GHit` dérivé de `G4VHit`.                                          |
| Calcule la dose                       | Les actions `Event` et `Run` combinent les contributions de tous les fils d’exécution.                  |
| Enregistre les résultats              | Le module de sortie sélectionné écrit l’identifiant du détecteur, l’énergie déposée et la dose.         |
{: .zebra}


[Voir l’exemple de base B1](/home/examples/basic/b1) ·
[Explorer les données de sortie du dosimètre](/home/documentation/sensitivity/dosimeter/)

<br/>


## Domaines d’application

- **Rayonnements et médecine.** Exemple : [Mesurer le rayonnement absorbé par un organe](/home/examples/basic/cad)
- **Espace et blindage.**
- **Détecteurs de particules.** Exemple : [Un détecteur de flux simple](/home/examples/basic/simple_flux) ?
- **Optique.** Exemple : [Lumière Tcherenkov](/home/examples/optical/cherenkov) ?
- **Champs magnétiques.** Exemple : [Un dipôle simple](/home/examples/fields/dipole)
- **Enseignement.**

Voir aussi les [exemples](/home/examples)

<br/>

## Essayez GEMC dans votre navigateur

**Aucune installation requise.** Sélectionnez un badge pour ouvrir un notebook Jupyter. Lancez la simulation,
modifiez la géométrie ou le faisceau et observez l’évolution des résultats.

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

Faites pivoter chaque modèle pour l’examiner sous différents angles. Sélectionnez son titre pour ouvrir l’exemple.
Les modèles de CLAS12 présentent les différents détecteurs d’une expérience de physique des particules en activité.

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

## Écrivez du code, visualisez la géométrie, simulez-la avec Geant4 et analysez les résultats

La vidéo suivante montre le code de l’exemple [Un détecteur de flux simple](/home/examples/basic/simple_flux).
Dès son exécution, `pyVista` affiche la géométrie. GEMC lance ensuite la simulation de cette géométrie avec Geant4.
Les hits sont recueillis et analysés.

Consultez également le [guide de démarrage rapide](/home/documentation/quickstart/) pour configurer une cible
de méthane gazeux et compter les particules qui traversent un détecteur situé en aval de la cible.

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

Cet extrait de la configuration montre comment placer un plan de faible épaisseur en aval de la cible.
GEMC enregistre un hit de type %%flux%% chaque fois qu’une particule traverse le plan.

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

Décrivez votre expérience une seule fois et modifiez-la à volonté sans avoir à recompiler le code.
GEMC stocke la géométrie et les matériaux dans une base de données ASCII ou SQLite distincte du moteur de simulation.
Vous pouvez réutiliser le même modèle avec un autre faisceau ou modifier un composant sans toucher aux autres.

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC enregistre les résultats au format ASCII, CSV, JSON ou ROOT. Utilisez `gemc-analyzer` pour représenter graphiquement les données de fichiers CSV ou ROOT.

Pour les applications avancées, vous pouvez étendre les fonctionnalités de GEMC à l’aide de modules C++ pour
la réponse des détecteurs, l’émulation de l’électronique, les champs magnétiques, les sources de particules et les formats de sortie.

<br/><br/>

## Variantes de géométrie et runs

Chaque version d’une même géométrie de base peut être identifiée par une chaîne de caractères (%%variation%%) ou un entier (%%run%%).
Ces identifiants permettent d’exécuter GEMC avec diverses configurations ou de suivre l’évolution de la géométrie au cours du temps.
Par exemple, pour CLAS12, nous utilisions `rga_fall2018`, `rgm_summer2022`, etc. pour sélectionner une configuration
expérimentale. Le numéro de %%run%% servait à sélectionner les constantes d’étalonnage appropriées.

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

Si vous utilisez GEMC, veillez à citer l’article suivant :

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
d’attribution et les remerciements aux tiers. Le logiciel dépend également de composants tiers distribués
sous des licences distinctes, notamment Geant4, CLHEP, Qt, ROOT, SQLite et Assimp.

<br/><br/>

<hr/>

## Un mot personnel de Maurizio Ungaro

Lors de la conception des détecteurs de CLAS12, j’ai eu le privilège de travailler avec un groupe extraordinaire
de physiciens. Chacun savait concevoir des instruments complexes, en réaliser des prototypes, les construire,
les tester et les installer. Je me souviens de réunions où nous esquissions des idées sur le papier. Plus tard,
je pouvais reconnaître et admirer ces mêmes traits de crayon dans le résultat final.

Je tenais à ce que ces physiciens participent directement aux simulations Geant4, car ils connaissaient
de première main la géométrie et la réponse des détecteurs. Je voulais leur permettre de créer un volume,
de le déplacer ou d’essayer un autre matériau sans avoir à apprendre au préalable à utiliser Geant4 ou à programmer en C++.

C’est pourquoi j’ai créé GEMC. J’espère qu’il vous aidera à mener à bien votre projet et à répondre à vos questions, quel que soit votre domaine.

Si vous utilisez GEMC dans vos recherches ou votre enseignement, j’aimerais beaucoup savoir sur quoi vous travaillez.
Si un point vous semble obscur ou si un exemple vous serait utile, n’hésitez pas à [m’écrire](mailto:{{ site.email }}).
Vous pouvez également [signaler un problème](https://github.com/gemc/src/issues).
