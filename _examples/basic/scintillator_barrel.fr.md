---
layout: default
title: "Scintillator Barrel"
permalink: /examples/basic/scintillator_barrel.html
lang: fr
human_reviewed: false
---

# Tonneau de scintillateurs
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

Comment disposer des lattes scintillantes autour d'un cylindre sans laisser de grands espaces ?

Utilisez `distribute_on_circle` pour placer 48 lattes trapézoïdales à intervalles angulaires réguliers.
Calculez leurs largeurs de manière à ce que les faces voisines se touchent presque.


{% assign example = site.data.examples | where: "title", "Scintillator Barrel" | first %}
Vous pouvez exécuter cet exemple dans votre navigateur : [![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## Démarrage rapide

Copiez l'exemple dans votre répertoire courant.
Pour créer la géométrie et simuler 3 événements :

```shell
gemc-example basic/scintillator_barrel
cd scintillator_barrel
./scintillator_barrel.py
gemc scintillator_barrel.yaml
```

<br/>

## Géométrie

La géométrie est définie dans `scintillator_barrel.py`. Le volume monde (une boîte nommée %%root%%) contient
48 volumes %%paddle%% identiques disposés en anneau :

- Chaque %%paddle%% est un trapézoïde général `G4Trap` (%%G4_PLASTIC_SC_VINYLTOLUENE%%) dont la
  face la plus large est orientée radialement vers l'extérieur et la plus étroite vers l'axe du faisceau.
- Les lattes sont dimensionnées à l'aide de la formule de la corde pour que les faces externes soient jointives :
  - demi-largeur externe : `pX  = (radius + pY) × sin(π/n)`
  - demi-largeur interne : `pLTX = (radius − pY) × sin(π/n)`
- `distribute_on_circle(n=48, radius=400 mm, align=True, axis='z')` positionne et fait pivoter chaque
  copie autour de l'axe z par pas réguliers de 7,5°.

Consultez la documentation des [fonctions utilitaires de structure](/home/documentation/geometry/structure)
pour obtenir la référence complète de l'API `distribute_on_circle` et les principes géométriques du dimensionnement.

Visionneuse interactive (tonneau complet de 48 lattes) :

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/scintillator_barrel/scintillator_barrel.vtksz"
  title="Interactive VTK.js view of the scintillator_barrel geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## Liste de physique

La liste de physique `QBBC` est sélectionnée par défaut dans le fichier YAML avec `phys_list: QBBC`.

{% include notes/physics-list-note.md %}

<br/>

## Générateur

La cinématique des particules est définie dans le fichier YAML :

```yaml
gparticle:
  - name: proton
    p: 500*MeV
    theta: 90*deg
    delta_phi: 360*deg
    multiplicity: 3
```

Pour en savoir plus, consultez également la [documentation du générateur interne]( /home/documentation/generator/internal ).

<br/>

## Numérisation

La numérisation %%flux%% et un identifiant de latte unique sont attribués à chaque volume %%paddle%% :

```python
paddle.digitization = "flux"
# ...
v.set_identifier("paddle", i)
```

Pour en savoir plus, consultez la [documentation sur le flux]( /home/documentation/sensitivity/flux ).

<br/>

## L'API `distribute_on_circle`

La méthode `distribute_on_circle` de `GVolume` réplique le volume modèle `n` fois
sur un cercle de rayon `radius`. Avec `align=True`, chaque copie subit également une rotation
autour de l'axe choisi d'un angle égal à sa position angulaire φᵢ, ce qui maintient le repère local
de chaque latte dans l'alignement radial :

```python
for i, v in enumerate(paddle.distribute_on_circle(n, radius, align=True, axis='z')):
    v.set_identifier("paddle", i)
    v.publish(cfg)
```

La méthode renvoie une liste de copies indépendantes de `GVolume`, une par pas angulaire, chacune nommée
`<name>_i` et placée aux coordonnées `(radius·cos φᵢ, radius·sin φᵢ, 0)`.
La référence complète de l'API figure dans la documentation des [fonctions utilitaires de structure](/home/documentation/geometry/structure).

<br/>

## Utilisation

### Construction du détecteur

Utilisez le script Python `scintillator_barrel.py` pour construire le détecteur. Par défaut, la configuration
est enregistrée dans un fichier SQLite nommé `gemc.db`. Les options de ligne de commande permettent de définir
le type de base de données, les variantes et le numéro de run.

Pour en savoir plus, consultez également la page [Construction de la géométrie]( /home/documentation/geometry/geometry_building ).

<br/>

### Exécution de GEMC

Le fichier `scintillator_barrel.yaml` permet de lancer la simulation. Ajoutez `-gui` pour passer en mode interactif :

```shell
gemc scintillator_barrel.yaml -gui
```

Modifiez `scintillator_barrel.yaml` selon vos besoins, notamment pour changer le nombre d'événements,
augmenter le nombre de threads ou sélectionner les formats de sortie.

<br/>

## Simulation des événements

La vue ci-dessous montre le tonneau dans l'axe du faisceau après un événement au cours duquel 3 protons
sont émis radialement vers l'extérieur à θ = 90°. Chaque proton traverse une latte scintillante.

{% include figure.html
src="/assets/images/examples/scintillator_barrel/gemc_view.png"
caption="Scintillator barrel viewed end-on along the beam axis. Three protons at θ = 90°
travel radially outward, each depositing energy in one paddle."
%}

<br/>

## Sortie

L'option %%gstreamer%% permet de choisir les noms des fichiers de sortie et leur format :

```yaml
gstreamer:
  - format: csv
    filename: barrel
```

Pour en savoir plus, consultez également la [documentation sur les sorties]( /home/documentation/output ).

<br/>

## Tracé de graphiques avec l'analyseur GEMC

Exécutez d'abord GEMC avec 1 000 événements. La configuration YAML par défaut génère les flux CSV destinés à l'analyseur.

```shell
gemc scintillator_barrel.yaml -n=1000
```

Tracez l'énergie totale déposée par impact :

```shell
gemc-analyzer barrel_t0_digitized.csv totEdep --kind csv
```

![scintillator_barrel énergie totale déposée par impact][scintillator_barrel-analyzer_totEdep]{:width="70%"}

[scintillator_barrel-analyzer_totEdep]: /home/assets/images/examples/scintillator_barrel/analyzer_totEdep.png

Tracez l'énergie vraie de la particule associée à chaque trace :

```shell
gemc-analyzer barrel_t0_true_info.csv E --kind csv --data true_info
```

![scintillator_barrel énergie vraie de la particule associée à chaque trace][scintillator_barrel-analyzer_true_energy]{:width="70%"}

[scintillator_barrel-analyzer_true_energy]: /home/assets/images/examples/scintillator_barrel/analyzer_true_energy.png

## Pistes à explorer

- Modifiez le nombre de lattes et recalculez leurs largeurs. Examinez l'anneau dans l'axe du cylindre.
- Gardez le nombre de lattes constant et augmentez le rayon. Quelle largeur doit avoir chaque latte ?
