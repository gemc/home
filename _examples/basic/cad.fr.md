---
layout: default
title: "CAD example"
permalink: /examples/basic/cad.html
lang: fr
human_reviewed: false
---

# Exemple CAD
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

Quelle quantité de rayonnement atteint le cœur et les poumons depuis une source placée à l'intérieur d'un
modèle du foie ?

Importez trois modèles anatomiques sous forme de maillages STL et simulez les photons émis par une source
d'iridium-192 placée dans le foie. Les détecteurs %%flux%% enregistrent l'énergie déposée dans chaque organe.
Le script `plot_dose.py` la convertit en dose absorbée et estime le temps d'irradiation correspondant aux
photons simulés.

Ce modèle simplifié illustre la curiethérapie à des fins d'enseignement et de recherche. Il ne constitue pas
un plan de traitement clinique.

<br/>

## Démarrage rapide

Copiez l'exemple dans votre répertoire courant. Pour téléverser les définitions CAD, exécuter 200 événements
produisant une sortie CSV, et tracer la dose dans chaque organe :

```shell
gemc-example basic/cad
cd cad
./cad.py
gemc cad.yaml -n=200
./plot_dose.py
```

<br/>

## Géométrie

La géométrie est définie de manière déclarative dans `stls/cad__default.yaml` et téléversée dans `gemc.db` par
`cad.py`.

Le système CAD nommé %%stls%% contient :

- %%heart_NIH3D%%, un maillage de cœur en matériau sanguin.
- %%respiratory_NIH3D%%, un maillage de poumon translucide réalisé avec %%G4_LUNG_ICRP%%.
- %%liver_NIH3D%%, un maillage de foie en tissu mou.

Chaque entrée de `stls/cad__default.yaml` définit le fichier de maillage, le matériau, la couleur, l'échelle,
la position et l'identifiant. La valeur %%system%% doit correspondre à la fois au nom `gsystem` dans
`cad.yaml` et au répertoire contenant les fichiers STL. Les trois organes sont centrés sur l'axe y (chaque
centroïde a `x = z = 0`) et empilés le long de y, et le maillage du poumon — conçu trachée vers le bas —
comporte une `rotation` de 180° autour de z qui le remet dans le bon sens.

Voir aussi la [documentation sur les imports CAD](/home/documentation/geometry/cad_imports) pour plus
d'informations.

Visualiseur interactif :

<iframe
  src="/home/assets/vtkjs-viewer.html?fileURL=/home/assets/images/examples/cad/cad.vtksz"
  title="Interactive VTK.js view of the CAD organ geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## Liste de physique

`FTFP_BERT` est utilisée par défaut, sélectionnée dans le fichier YAML avec `phys_list: FTFP_BERT`.

{% include notes/physics-list-note.md %}

<br/>

## Générateur

La cinématique des particules est définie dans le fichier YAML :

```yaml
gparticle:
  - name: gamma
    p: 380*keV
    delta_p: 120*keV
    multiplicity: 300
    theta: 90*deg
    delta_theta: 90*deg
    randomThetaModel: cosine
    phi: 180*deg
    delta_phi: 180*deg
    vx: 0*mm
    vy: -140*mm
    vz: 0*mm
    delta_vx: 20*mm
    delta_vy: 20*mm
    delta_vz: 20*mm
    randomVertexModel: sphere
```

Ceci modélise une **source clinique de curiethérapie HDR à l'iridium-192** chargée dans le foie :

- **Énergie** — l'Ir-192 émet un spectre de raies (raies dominantes de 0,30 à 0,61 MeV). Il est approximé ici
  par des photons à l'énergie photonique moyenne d'environ 0,38 MeV, élargie par `delta_p` pour couvrir le
  spectre.
- **Position** — le vertex est le centroïde du foie en coordonnées monde, `(0, -140, 0) mm`, réparti
  uniformément à l'intérieur d'une sphère d'environ 35 mm (`randomVertexModel: sphere` utilise `|delta_v|`
  comme rayon) afin de reproduire la région de séjour chargée. Les organes sont empilés le long de l'axe y
  (`x = z = 0`), avec le cœur à l'origine, le foie juste en dessous et les poumons au-dessus.
- **Direction** — émission isotrope sur 4π : échantillonnage `cosine` de θ sur 0–180° combiné à un φ uniforme
  sur 0–360°.

Voir aussi la [documentation du générateur interne](/home/documentation/generator/internal) pour plus
d'informations.

<br/>

## Numérisation

Chaque organe est configuré comme détecteur sensible %%flux%% dans `stls/cad__default.yaml` :

```yaml
defaults:
  digitization: flux

volumes:
  - name: heart_NIH3D
    identifier: "organ: 1"
```

La numérisation %%flux%% est un détecteur en **mode événement** : il écrit une ligne de sortie par coup,
chaque ligne portant l'%%identifier%% de l'organe et l'énergie déposée %%totEdep%%. C'est ce qui permet à une
seule exécution de distinguer séparément les trois organes.

> La numérisation %%dosimeter%% intégrée calculerait également la dose, mais il s'agit d'un détecteur en **mode
> exécution** qui accumule tous les coups partageant le nom de son détecteur sensible dans un unique
> enregistrement sommé. Comme les trois organes partagent le même nom `dosimeter`, ils se réduiraient à un
> seul nombre. L'utilisation de %%flux%% conserve l'identité par organe sur chaque coup.

### Dose absorbée

`plot_dose.py` additionne l'énergie déposée par organe et la divise par la masse de l'organe pour obtenir la
dose absorbée :

$$
D_{\text{organ}} = \frac{\sum_i \mathrm{totEdep}_i}{m_{\text{organ}}},
\qquad
m_{\text{organ}} = \rho \, V_{\text{mesh}}
$$

où la somme porte sur les coups de l'organe, \\(\rho\\) est la densité du matériau assigné
(`gemc cad.yaml -printSystemsMaterials` indique 1,06, 1,04 et 1,03 g/cm³ pour les matériaux sang, poumon et
tissu mou) et \\(V_{\text{mesh}}\\) est le volume du maillage CAD (volume signé natif × le cube de l'échelle
uniforme `scale`). Un gray est un joule par kilogramme, \\(1\,\mathrm{Gy} = 1\,\mathrm{J/kg}\\).

### Temps d'irradiation

La simulation émet un nombre fixe de photons ; le **temps d'irradiation réel** correspondant est le temps
qu'une source d'Ir-192 d'activité \\(A\\) met pour émettre ce nombre de photons. Avec un rendement photonique
\\(Y\\) (photons par désintégration), la source émet \\(R = A\,Y\\) photons par seconde ; ainsi, pour
\\(N_\gamma = N_{\text{events}} \times m\\) photons simulés (multiplicité \\(m\\)) :

$$
R = A \, Y,
\qquad
t_{\text{rad}} = \frac{N_\gamma}{A \, Y}
$$

`plot_dose.py` utilise par défaut une source HDR nominale, \\(A = 10\ \mathrm{Ci} = 3.7\times10^{11}\\) Bq, et
\\(Y = 2.3\\) photons par désintégration d'Ir-192 (l'intensité sommée des raies gamma) ; les deux sont
ajustables avec `--activity` et `--yield`. Comme la dose et \\(t_{\text{rad}}\\) varient toutes deux
linéairement avec \\(N_\gamma\\), la dose absorbée par unité de temps de traitement (le débit de dose) est
\\(D_{\text{organ}} / t_{\text{rad}}\\), et une dose thérapeutique complète est atteinte en augmentant le
nombre de photons (de manière équivalente, le temps de séjour).

Voir la [documentation du dosimètre](/home/documentation/sensitivity/dosimeter) pour plus d'informations.

<br/>

## Utilisation

### Construction du détecteur

Utilisez le script Python `cad.py` pour téléverser les définitions CAD. Le script lit
`stls/cad__default.yaml` et enregistre la configuration dans un fichier SQLite nommé `gemc.db`.

```shell
./cad.py
```

{% include notes/python-api-note.md %}

Voir aussi la page [Construction de la géométrie](/home/documentation/geometry/geometry_building) pour plus
d'informations.

<br/>

### Exécution de GEMC

Le fichier `cad.yaml` peut être utilisé pour lancer la configuration. Ajoutez `-gui` pour exécuter de manière
interactive :

```shell
gemc cad.yaml -gui
```

Modifiez `cad.yaml` selon vos besoins, en particulier pour ajouter des particules, contrôler le nombre de
threads ou changer la sortie.

<br/>

## Exécution des événements

{% include figure.html
src="/assets/images/examples/cad/gemc_view.png"
caption="CAD simulation: an Iridium-192 brachytherapy source inside the liver emits photons
isotropically, depositing dose in the imported liver, heart, and lung meshes."
%}

<br/>

## Sortie

L'option %%gstreamer%% sélectionne le nom et le format du fichier de sortie :

```yaml
gstreamer:
  - format: csv
    filename: organs
```

{% include notes/output-note.md %}

Voir aussi la [documentation sur la sortie](/home/documentation/output) pour plus d'informations.

<br/>

## Tracé de la dose dans chaque organe

Exécutez d'abord GEMC pour que les flux CSV du flux soient écrits (un plus grand nombre d'événements offre de
meilleures statistiques aux organes à risque) :

```shell
gemc cad.yaml -n=200
```

Tracez ensuite la dose par organe avec `plot_dose.py`. Il lit `organs_t0_digitized.csv`, affiche l'énergie
déposée, la masse et la dose par organe, et dessine le graphique à barres :

```shell
./plot_dose.py                       # nominal 10 Ci Ir-192 source
./plot_dose.py --activity 5          # a weaker 5 Ci source (rescales the irradiation time)
./plot_dose.py --save organs_dose.png
```

![cad dose per organ][cad-dose_per_organ]{:width="70%"}

Le foie, qui héberge la source, absorbe de loin la dose la plus importante ; le cœur juste au-dessus de lui et
les poumons en haut de la pile reçoivent une dose diffusée bien plus faible — la localisation qui rend la
curiethérapie attrayante. Le titre indique le temps d'irradiation à l'Ir-192 que représente le nombre de
photons simulés (voir [Temps d'irradiation](#irradiation-time) ci-dessus).

[cad-dose_per_organ]: /home/assets/images/examples/cad/dose_per_organ.png


## Tracé avec l'analyseur GEMC

Exécutez d'abord GEMC avec 200 événements. Le fichier YAML par défaut écrit les flux CSV de l'analyseur.

```shell
gemc cad.yaml -n=200
```

Tracez l'énergie totale déposée par coup :

```shell
gemc-analyzer organs_t0_digitized.csv totEdep --kind csv
```

![cad total energy deposited per hit][cad-analyzer_totEdep]{:width="70%"}

[cad-analyzer_totEdep]: /home/assets/images/examples/cad/analyzer_totEdep.png

## À essayer

- Comparez les doses des organes dans le graphique. Quel organe contient la source ?
- Relancez le script de tracé avec une activité différente. Qu'est-ce qui change : la dose pour les photons
  simulés ou le temps qu'ils représentent ?
