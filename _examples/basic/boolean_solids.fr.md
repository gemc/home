---
layout: default
title: "Boolean Solids"
permalink: /examples/basic/boolean_solids.html
lang: fr
human_reviewed: false
---

# Exemple de solides booléens
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

Cet exemple illustre les opérations sur les solides booléens de GEMC. Il construit trois solides placés
à partir de volumes composants non placés : une plaque avec un trou soustrait, une croix issue d'une union,
et une lentille issue de l'intersection de deux sphères.

<br/>

## Démarrage rapide

Copiez l'exemple dans votre répertoire courant.
Pour créer la géométrie et exécuter 10 événements :

{% include notes/example-copy-note.md example="basic/boolean_solids" %}

```shell
gemc-example basic/boolean_solids
cd boolean_solids
./boolean_solids.py
gemc boolean_solids.yaml -n=10
```

<br/>

## Géométrie

La géométrie est définie dans `boolean_solids.py`.

Le monde (une boîte nommée %%root%%) contient trois volumes booléens visibles :

| Volume | Opération | Composants |
|--------|-----------|------------|
| %%plate_with_hole%% | soustraction | %%plate_box - plate_hole%% |
| %%cross%% | union | %%bar + bar_rotated%% |
| %%lens%% | intersection | %%sphere_one * sphere_two%% |

Les volumes composants utilisent le matériau spécial %%Component%%. Ils définissent les opérandes de
l'expression booléenne mais ne sont pas placés comme volumes de détecteur visibles. Les volumes booléens
résultants sont placés comme tout autre `GVolume`, avec leur propre matériau, couleur, position et rotation.

Visualiseur interactif :

{% assign boolean_solids_vtksz = "/assets/images/examples/boolean_solids/boolean_solids.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ boolean_solids_vtksz }}"
  title="Interactive VTK.js view of the boolean solids geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## Expressions booléennes

Un solide booléen est sélectionné en affectant %%solidsOpr%% :

```python
plate.solidsOpr = 'plate_box - plate_hole'
cross.solidsOpr = 'bar + bar_rotated'
lens.solidsOpr = 'sphere_one * sphere_two'
```

Le premier opérande est évalué à sa propre origine. Le second opérande utilise sa propre position et sa
propre rotation par rapport au premier opérande. Par exemple, %%plate_hole%% est décalé de 30 mm avant
d'être soustrait de %%plate_box%%, de sorte que le trou est décentré.

<br/>

## Générateur

La cinématique des particules est définie dans le fichier YAML :

```yaml
gparticle:
  - name: e-
    p: 500*MeV
    theta: 90*deg
    vx: -40*cm
    delta_vx: 12*cm
    randomVertexModel: uniform
```

Consultez également la [documentation du générateur interne]( /home/documentation/generator/internal ) pour
plus d'informations.

<br/>

## Utilisation

### Construction du détecteur

Utilisez le script Python `boolean_solids.py` pour construire le détecteur. Par défaut, la configuration est
stockée dans un fichier SQLite nommé `gemc.db`.

```shell
./boolean_solids.py
```

Consultez également la page [Construction de la géométrie]( /home/documentation/geometry/geometry_building )
pour plus d'informations.

<br/>

### Exécution de GEMC

Le fichier `boolean_solids.yaml` peut être utilisé pour exécuter la configuration. Ajoutez `-gui` pour une
exécution interactive :

```shell
gemc boolean_solids.yaml -gui
```

<br/>

## Exécution des événements

{% include figure.html
src="/assets/images/examples/boolean_solids/gemc_view.png"
caption="Boolean solids simulation: electrons crossing the subtraction, union, and intersection volumes."
%}
