---
layout: default
title: "Mirrors"
permalink: /examples/optical/mirrors.html
lang: fr
human_reviewed: false
---

# Exemple de miroirs
<hr style="height:4px;border:0;background:#4a90e2;">

Cet exemple illustre les surfaces optiques (« miroirs ») de GEMC. Trois électrons identiques de 1 GeV
traversent un radiateur gazeux à faible indice de réfraction, chacun visant le centre d'une plaque réflectrice.
Les photons Cherenkov restent dans un cône étroit dirigé vers l'avant autour de chaque électron et atteignent
la plaque correspondante. Chaque plaque illustre une définition de miroir différente :

* %%polished_metal%% - surface d'enveloppe `dielectric_metal` / `polished` / `unified` avec une table de
  réflectivité explicite : un miroir classique à revêtement métallique ;
* %%rough_metal%% - la même surface d'enveloppe avec une finition `ground` : la réflexion se fait dans un
  lobe spéculaire (%%specularlobe%% = 1) dont l'étalement est défini par %%sigmaAlpha%% ;
* %%semi_transparent%% - un miroir semi-réfléchissant défini comme une **surface frontière** entre le
  radiateur et sa plaque : 60 % des photons sont réfléchis, 30 % sont transmis à travers la
  plaque (%%transmittance%%) et 10 % sont absorbés.

Chaque plaque renvoie ses photons vers son propre panneau de détection de photons situé en amont, qui utilise
la digitisation %%gPhotonDetector%% et est représenté dans la couleur du miroir correspondant. Les panneaux
sont ainsi soumis à des conditions identiques et seule la réflexion diffère. Un quatrième panneau compte les
photons transmis après leur traversée d'un grand espace derrière la plaque semi-transparente. Nombres relatifs
typiques de photons (panneau plat = 1) :

| Panneau | Surface | Nombre relatif |
|---|---|---|
| plat (doré) | polie, R = 0,90 | 1,00 |
| rugueux (rouge tomate) | lobe spéculaire, sigmaAlpha = 0,03 | environ 0,99 (image floue, légère perte) |
| semi (bleu) | réflexion, R = 0,60 | environ 0,69 (= 0,60 / 0,90) |
| arrière (bleu) | transmission, T = 0,30 | environ 0,37 (= 0,30 / 0,90) |

<br/>

## Démarrage rapide

Copiez l'exemple dans votre répertoire courant.
Pour créer la géométrie, simuler 10 événements et produire des fichiers de sortie CSV :

{% include notes/example-copy-note.md example="optical/mirrors" %}

```shell
gemc-example optical/mirrors
cd mirrors
./mirrors.py
gemc mirrors.yaml -n=10
```

<br/>

## Géométrie

La géométrie est définie dans `mirrors.py`. Le volume monde %%root%% contient un radiateur gazeux de 1 m^3
(%%radiatorGas%%, un gaz de démonstration d'indice de réfraction d'environ 1,001). À l'intérieur du radiateur :

* trois plaques minces au milieu du radiateur : deux plaques d'aluminium portant les surfaces d'enveloppe
  des miroirs, et la plaque semi-transparente, constituée du gaz du radiateur pour que les photons transmis
  poursuivent leur trajet sans perturbation, à laquelle s'applique la surface frontière %%semi_transparent%% ;
* trois panneaux de détection de photons en amont, chacun aligné avec une plaque et représenté dans la couleur
  du miroir correspondant, qui recueillent les photons réfléchis par cette plaque ;
* un long espace de transmission derrière la plaque semi-transparente, rempli d'un vide optique
  (indice de réfraction 1) afin que l'électron n'y émette aucune lumière Cherenkov et que les photons
  transmis puissent être observés pendant leur traversée ;
* un quatrième panneau à l'extrémité de cet espace, qui recueille les photons transmis.

Visualiseur interactif :

{% assign mirrors_vtk = "/assets/images/examples/mirrors/mirrors.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ mirrors_vtk }}"
  title="Interactive VTK.js view of the mirrors geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/mirrors/gemc_view.png"
caption="Mirrors simulation with 1 generated event."
%}

<br/>

## Définitions des miroirs

Chaque miroir est un `GMirror` publié avec la géométrie :

```python
polished = GMirror("polished_metal")
polished.type = "dielectric_metal"
polished.finish = "polished"
polished.model = "unified"
polished.border = "SkinSurface"
polished.photonEnergy = "2.0*eV 3.0*eV 4.0*eV 5.0*eV 6.0*eV"
polished.reflectivity = "0.90 0.90 0.89 0.88 0.87"
polished.publish(cfg)
```

et les volumes y font référence par leur nom :

```python
plate.mirror = "polished_metal"
```

Consultez la [documentation sur les miroirs](/home/documentation/optical/mirrors) pour une description
complète des champs.

<br/>

## Physique

La carte de pilotage active la physique optique :

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics
```

L'exécution de l'exemple affiche les surfaces créées par GEMC :

```text
G4World: created optical surface <mirrors/polished_metal> type <dielectric_metal>,
finish <polished>, model <unified>
G4World: created 3 optical surfaces, attached to 2 skin and 1 border logical surfaces
```


## Tracé avec l'analyseur GEMC

Exécutez d'abord GEMC avec 10 événements. Le fichier YAML par défaut produit les flux CSV de l'analyseur.

```shell
gemc mirrors.yaml -n=10
```

### y en fonction de x par panneau

Les graphiques ci-dessous répartissent les positions d'impact des photons optiques selon %%panel%%. Le panneau
arrière qui recueille les photons transmis dispose de son propre graphique, distinct de celui du panneau
recueillant les photons réfléchis par le miroir semi-transparent. Le nombre affiché sur chaque image correspond
au nombre de lignes sélectionnées dans le flux de données de vérité de simulation.

| | |
|:---:|:---:|
| ![panneau plat : y en fonction de x][mirrors-flat-panel-yvsx] | ![panneau rugueux : y en fonction de x][mirrors-rough-panel-yvsx] |
| panneau plat en réflexion<br>nombre = 2 445 | panneau rugueux en réflexion<br>nombre = 2 269 |
| ![panneau semi-transparent : y en fonction de x][mirrors-semi-panel-yvsx] | ![panneau arrière : y en fonction de x][mirrors-back-panel-yvsx] |
| panneau semi-transparent en réflexion<br>nombre = 1 681 | panneau arrière en transmission<br>nombre = 918 |

[mirrors-flat-panel-yvsx]: /home/assets/images/examples/mirrors/flat_panel_y_vs_x.png
[mirrors-rough-panel-yvsx]: /home/assets/images/examples/mirrors/rough_panel_y_vs_x.png
[mirrors-semi-panel-yvsx]: /home/assets/images/examples/mirrors/semi_panel_y_vs_x.png
[mirrors-back-panel-yvsx]: /home/assets/images/examples/mirrors/back_panel_y_vs_x.png
