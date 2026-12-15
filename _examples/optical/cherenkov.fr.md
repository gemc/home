---
layout: default
title: "Cherenkov"
permalink: /examples/optical/cherenkov.html
lang: fr
human_reviewed: false
---

[low-img]: /home/assets/images/examples/cherenkov/low_index_radiator.png
[medium-img]: /home/assets/images/examples/cherenkov/medium_index_radiator.png
[high-img]: /home/assets/images/examples/cherenkov/high_index_radiator.png
[lowy-img]: /home/assets/images/examples/cherenkov/low_index_radiator_y_vs_x.png
[mediumy-img]: /home/assets/images/examples/cherenkov/medium_index_radiator_y_vs_x.png
[highy-img]: /home/assets/images/examples/cherenkov/high_index_radiator_y_vs_x.png


# Exemple Cherenkov 
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

Cet exemple montre comment activer le rayonnement Cherenkov dans un détecteur GEMC.
Les trois noms de radiateurs sont des désignations neutres utilisées à des fins de démonstration.
Leurs constantes optiques peuvent être non physiques et ne doivent pas être interprétées comme
des définitions de matériaux réels.

{% assign example = site.data.examples | where: "title", "Cherenkov" | first %}

Vous pouvez exécuter cet exemple dans votre navigateur : [![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## Démarrage rapide

Copiez l'exemple dans votre répertoire courant.
Pour créer la géométrie, simuler 1 événement et produire des fichiers de sortie ROOT et CSV :

{% include notes/example-copy-note.md example="optical/cherenkov" %}

```shell
gemc-example optical/cherenkov
cd cherenkov
./cherenkov.py
gemc cherenkov.yaml -n=1
```

<br/>

## Géométrie

La géométrie, présentée ci-dessous, est définie dans `cherenkov.py`. Elle est produite en trois variantes :
%%default%%, %%mediumIndexRadiator%% et %%highIndexRadiator%%.

Le volume monde (une boîte nommée %%root%%) contient une boîte %%radiator%%.
Le matériau du radiateur dépend de la variante sélectionnée :

{:.zebra .compact-table}

| variante | matériau | couleur | plage d'indice de réfraction |
|-----------|----------|-------|------------------------|
| %%default%% | %%lowIndexRadiator%% | rouge | 1.0010-1.0013 |
| %%mediumIndexRadiator%% | %%mediumIndexRadiator%% | bleu | 1.0110-1.0150 |
| %%highIndexRadiator%% | %%highIndexRadiator%% | vert | 1.0500-1.0530 |


- un détecteur %%gPhotonDetector%% composé de quatre boîtes (%%detector_left%%, %%detector_right%%,
  %%detector_top%% et %%detector_bottom%%). Cela laisse une petite ouverture au centre pour le faisceau.

Visualiseur interactif :

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/cherenkov/cherenkov.vtksz"
  title="Interactive VTK.js view of the Cherenkov geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/cherenkov/high_index_radiator.png"
caption="Cherenkov geometry with 1 generated electron. The highIndexRadiator volume (green, style = 2 renders it as a cloud) is the medium generating Cherenkov radiation."
%}


<br/>

## Liste de physique

`FTFP_BERT + G4OpticalPhysics` est utilisée par défaut dans le fichier YAML.
La composante de physique optique est nécessaire pour produire des photons optiques.

{% include notes/physics-list-note.md %}

<br/>

## Générateur

La cinématique des particules est définie dans le fichier YAML :

```yaml
gparticle:
  - name: e-
    p: 1000*MeV
    vz: -50*cm
```

Voir aussi la [documentation du générateur interne]( /home/documentation/generator/internal )
pour plus d'informations.


<br/>


## Digitisation

Les propriétés de sensibilité des volumes du détecteur sont définies dans `cherenkov.py`
avec la digitisation %%gPhotonDetector%% (l'une des routines fournies avec GEMC).

L'identifiant %%identifier%% sert à distinguer les différentes boîtes du détecteur :

```python
backplate.digitization = "gPhotonDetector"
backplate.set_identifier("detector", panel_id)
```

Voir la [documentation sur le flux]( /home/documentation/sensitivity/gPhotonDetector ) pour plus d'informations.


<br/>

## Utilisation

### Construction du détecteur

Utilisez le script Python `cherenkov.py` pour construire le détecteur.
Par défaut, la configuration est stockée dans un fichier SQLite nommé `gemc.db`.
Les options de ligne de commande permettent de définir le type de base de données, les variantes et le numéro de run.

Voir aussi la [documentation sur la construction de la géométrie]( /home/documentation/geometry/geometry_building )
pour plus d'informations.

<br/>

### Exécution de GEMC

Le fichier `cherenkov.yaml` permet de lancer la simulation avec cette configuration.
Ajoutez `-gui` pour une exécution interactive :

```shell
gemc cherenkov.yaml -gui
```

Le fichier YAML définit `g4view.cloudPoints: 60000` afin que les volumes représentés sous forme de nuages de points
soient suffisamment denses pour les captures d'écran du rendu de la géométrie.

Modifiez `cherenkov.yaml` selon vos besoins, notamment pour ajouter des particules,
contrôler le nombre de threads ou modifier la sortie.
La digitisation %%gPhotonDetector%% enregistre les photons optiques même lorsqu'ils déposent une énergie nulle ;
%%recordZeroEdep%% n'est donc pas nécessaire pour cet exemple.

<br/>

### Variantes

Dans le fichier YAML, la variante est définie sur %%mediumIndexRadiator%%.
Vous pouvez la remplacer par %%default%% ou %%highIndexRadiator%% pour changer de matériau. Par exemple :

```yaml
gsystem:
  - name: cherenkov
    variation: highIndexRadiator
```

Les différents matériaux de radiateur produisent des quantités de photons et des angles d'émission différents,
comme illustré ci-dessous.
Leurs constantes optiques sont des valeurs de démonstration et peuvent être non physiques.
Utilisez le nom de la variante dans le nom de fichier de %%gstreamer%%
pour obtenir des fichiers de sortie distincts pour chaque variante.


<br/>

|:---:|:---:|:---:|
| ![radiateur à faible indice](/home/assets/images/examples/cherenkov/low_index_radiator.png) | ![radiateur à indice moyen](/home/assets/images/examples/cherenkov/medium_index_radiator.png) | ![radiateur à indice élevé](/home/assets/images/examples/cherenkov/high_index_radiator.png) |
| ![radiateur à faible indice : y en fonction de x](/home/assets/images/examples/cherenkov/low_index_radiator_y_vs_x.png) | ![radiateur à indice moyen : y en fonction de x](/home/assets/images/examples/cherenkov/medium_index_radiator_y_vs_x.png) | ![radiateur à indice élevé : y en fonction de x](/home/assets/images/examples/cherenkov/high_index_radiator_y_vs_x.png) |

<p class="image-caption">
  À gauche : <span class="gstring">lowIndexRadiator</span>, au centre : <span class="gstring">mediumIndexRadiator</span>, à droite : <span class="gstring">highIndexRadiator</span>.
</p>

<br/>

## Simulation des événements

{% include figure.html
src="/assets/images/examples/cherenkov/gemc_view.png"
caption="Cherenkov simulation: electron beam entering the radiator volume."
%}

<br/>

## Sortie

L'option %%gstreamer%% sélectionne les noms des fichiers de sortie et leur format :


```yaml
gstreamer:
  - format: csv
    filename: cherenkov
```

Comme %%gPhotonDetector%% effectue une digitisation par événement, GEMC produit un fichier de sortie par thread.
Pour les fichiers ROOT, vous pouvez utiliser `hadd` pour fusionner les fichiers.

Voir aussi la [documentation sur les sorties]( /home/documentation/output ) pour plus d'informations.

<br/>

## Tracé avec l'analyseur GEMC

Commencez par simuler 1 événement avec GEMC. Le fichier YAML par défaut écrit les flux CSV de l'analyseur.

```shell
gemc cherenkov.yaml -n=1
```

Tracez l'énergie totale déposée par impact :

```shell
gemc-analyzer cherenkov_t0_digitized.csv totEdep --kind csv
```

![énergie totale déposée par impact pour l'exemple Cherenkov][cherenkov-analyzer_totEdep]{:width="70%"}

[cherenkov-analyzer_totEdep]: /home/assets/images/examples/cherenkov/analyzer_totEdep.png

Tracez les positions des impacts, y en fonction de x :

```shell
gemc-analyzer cherenkov_t0_true_info.csv --kind csv --data true_info --plot yvsx --bins 80
```

![positions des impacts pour l'exemple Cherenkov, y en fonction de x][cherenkov-analyzer_yvsx]{:width="70%"}

[cherenkov-analyzer_yvsx]: /home/assets/images/examples/cherenkov/analyzer_yvsx.png
