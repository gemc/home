---
layout: default
title: "Generator manipulations"
permalink: /examples/basic/generator_manipulations.html
lang: fr
human_reviewed: false
---

# Manipulations du générateur
<hr style="height:4px;border:0;background:#4a90e2;">

Utilisez GEMC 0.5 ou une version ultérieure pour ces exemples.
Consultez le [guide d'installation]({{ site.baseurl }}/installation/) pour l'exécutable et l'environnement Python.

Onze cartes de pilotage indépendantes isolent l'étalement des vertex, les angles fixes et l'échantillonnage angulaire.
Chacune génère un geantino de 1 GeV dans la même petite cible tubulaire pour représenter un événement sur cible.
Les graphiques ci-dessous proviennent de simulations nouvellement exécutées :
5 000 tirages par carte, vérifiés à partir des enregistrements des particules générées avant le tracé.
Chaque cas comprend également sa propre vue GEMC de 100 événements.

{% assign source = "https://github.com/gemc/src/tree/main/examples/basic/generator_manipulations" %}
{% assign source_files = source | replace: "/tree/", "/blob/" %}
{% assign cases = site.data.generator_cases %}

[Parcourir l'exemple source]({{ source }}), avec sa géométrie, ses cartes YAML complètes et ses contrôles automatisés.

## Démarrage rapide

Copiez l'exemple depuis votre installation GEMC et générez sa géométrie ASCII :

{% include notes/example-copy-note.md example="basic/generator_manipulations" %}

```shell
gemc-example basic/generator_manipulations
cd generator_manipulations
python generator_manipulations.py -f ascii
gemc uniform_z.yaml -gui
```

Générez des événements avec la commande beam-on de l'interface graphique, puis ouvrez l'Analyzer.
Les cartes d'étalement XY préparent un graphique 2D de Y en fonction de X. L'étalement en Z et les angles fixes
préparent trois histogrammes ; les autres cartes préparent quatre graphiques.
Toutes les cartes activent l'accumulation entre les appels beam-on. Qt Charts est requis pour l'Analyzer graphique.
Exécutez une carte sans %%-gui%% pour produire un échantillon CSV de 5 000 événements avec une graine fixée :

```shell
gemc uniform_z.yaml
```

Chaque carte possède son propre préfixe de sortie. Par exemple, %%uniform_z%% produit les flux CSV des particules
générées et des informations de vérité utilisés pour vérifier que la cible enregistre exactement les vertex tirés.

## Géométrie et grandeurs enregistrées

Le volume monde sous vide contient un tube d'hydrogène liquide, centré à l'origine, de rayon 25 mm et de longueur
totale 40 mm, affiché avec une opacité de 20 % pour que les trajectoires restent visibles à travers la cible.
Sa sensibilité %%flux%% enregistre les particules qui y prennent naissance. L'étalement représente les vertex de
production des événements sur cible.
Les geantinos ne diffusent pas et ne créent pas de particules secondaires ; %%recordZeroEdep: true%% conserve
leurs impacts dans la cible. Ces configurations donnent ainsi un impact par particule tirée.

{% include figure.html
src="/assets/images/examples/generator_manipulations/gemc_view.png"
alt="Geantinos originating at smeared vertices inside the transparent cylindrical target"
caption="The shared tube target with 100 events from the uniform-Z card, rendered by GEMC."
%}

{% assign vtk = "/assets/images/examples/generator_manipulations/generator_manipulations.vtksz" %}
<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ vtk }}"
  title="Interactive view of the tube target"
  width="100%" height="420" loading="lazy"
  style="border:1px solid #d0d7de;">
</iframe>

Les graphiques des vertex utilisent %%vx%%, %%vy%% et %%vz%% issus des informations de vérité de la cible, en mm.
Ce sont les vertex d'origine des traces. Les champs %%avgx%%, %%avgy%% et %%avgz%% décrivent, quant à eux,
les positions à l'intérieur de la cible. Les graphiques angulaires utilisent les composantes conservées de
l'impulsion %%px%%, %%py%% et %%pz%%, en MeV/c.

Les figures du site web utilisent les fonctions de tracé de l'Analyzer de `pygemc` avec les variables et la
disposition définies dans le bloc %%ganalysis%% de chaque carte. Ces graphiques sont produits hors ligne à partir
des mêmes champs de données que ceux affichés dans l'interface graphique. Les figures d'étalement en Z du site
web placent X et Y au-dessus d'un histogramme de Z couvrant les deux colonnes ; la figure des angles fixes utilise
une rangée de trois histogrammes. L'interface graphique utilise sa disposition à un panneau ou à quatre emplacements.

## Cas des vertex

Les cartes d'étalement utilisent le centre décalé (2, -3, 0) mm pour montrer que des décalages aléatoires sont
ajoutés à la position nominale. L'étalement en Z utilise theta = 90 degrés ; les étalements XY et sphérique
utilisent theta = 45 degrés. Toutes les cartes d'étalement des vertex utilisent phi = 90 degrés.
Les étalements XY uniforme et gaussien font varier indépendamment les deux coordonnées transverses et affichent
des cartes 2D de Y en fonction de X. Des cartes distinctes d'étalement uniforme et gaussien en Z isolent
la dispersion longitudinale.

- %%uniform%% : chaque %%delta_vx%%, %%delta_vy%% ou %%delta_vz%% non nul est une demi-largeur autour de son centre.
- %%gaussian%% : chaque delta est un écart-type. Les fenêtres des graphiques unidimensionnels montrent cinq sigma ;
  ces limites d'affichage ne tronquent pas la génération. L'étalement gaussien en Z utilise sigma = 3 mm :
  la demi-longueur de la cible contient donc plus de six sigma. Les queues gaussiennes ne sont pas bornées ;
  on vérifie que les échantillons générés avec une graine fixée restent dans la cible.
- %%sphere%% : les points sont répartis uniformément dans tout le volume d'une sphère de rayon
  %%sqrt(delta_vx^2 + delta_vy^2 + delta_vz^2)%%. Les étalements (1, 2, 2) mm donnent un rayon de 3 mm, et non
  trois axes d'ellipsoïde. Les projections sur les coordonnées sont paraboliques et la fonction de répartition
  radiale vaut %%(r/R)^3%%.

{% assign vertex_cases = cases | where: "group", "Vertices" %}
{% for case in vertex_cases %}
### {{ case.title }}

{{ case.expected }}

[{{ case.name }}.yaml complet]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>Paramètres de la particule</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC : {{ case.view_events }} événements pour {{ case.title }}.{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## Cas angulaires

Les cartes angulaires fixent le vertex au centre de la cible, (0, 0, 0) mm. %%randomThetaModel%% prend en charge
%%uniform%%, %%gaussian%% et %%cosine%%.
Pour %%uniform%%, %%delta_theta%% est une demi-largeur ; pour %%gaussian%%, c'est un écart-type.
Le modèle %%cosine%% est uniforme en cos(theta) dans l'intervalle theta +/- delta_theta, ce qui donne une densité
proportionnelle à sin(theta), limitée à [0, 180] degrés.
Les cartes d'étalement de theta utilisent %%delta_theta: 20*deg%% et une valeur nominale de theta de 2 degrés.
L'échantillonnage uniforme couvre [-18, 22] degrés ; l'échantillonnage gaussien a une moyenne de 2 degrés et un
écart-type de 20 degrés. Un theta négatif inverse l'impulsion transverse : l'angle polaire reconstruit est positif
ou nul, avec un azimut décalé de 180 degrés.
L'échantillonnage en cosinus couvre [0, 22] degrés, car ses tirages sont limités aux angles polaires physiques.
Phi utilise toujours un échantillonnage uniforme de demi-largeur %%delta_phi%% ; il n'existe pas de %%randomPhiModel%%.

Pour une impulsion p, les composantes attendues sont :

```text
px = p sin(theta) cos(phi)
py = p sin(theta) sin(phi)
pz = p cos(theta)
```

La carte à theta et phi fixes règle ces angles respectivement à 3 et 45 degrés et n'affiche que les trois
histogrammes d'impulsion. Les cas d'échantillonnage de theta uniforme, gaussien et en cosinus affichent %%px%%
en ordonnée et %%pz%% en abscisse dans leurs graphiques 2D. Le cas d'échantillonnage de theta en cosinus donne
également une distribution uniforme de %%pz%%. Un theta fixe avec un étalement de phi décrit un arc
dans la projection %%px%%/%%py%%. Le cas de passage par 360 degrés ne présente aucune discontinuité de l'impulsion.
Les angles de la banque des particules générées sont stockés en radians ; les cartes de pilotage indiquent
explicitement les angles en degrés.

{% assign angular_cases = cases | where: "group", "Angles" %}
{% for case in angular_cases %}
### {{ case.title }}

{{ case.expected }}

[{{ case.name }}.yaml complet]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>Paramètres de la particule</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC : {{ case.view_events }} événements pour {{ case.title }}.{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## Vérifier et reproduire

Depuis une arborescence source GEMC configurée, exécutez les 11 vérifications :

```shell
meson test -C build --suite generator_manipulations --print-errorlogs
```

Les vérifications exigent que chaque vertex soit dans la cible et qu'un impact dans la cible soit enregistré
par tirage. Elles vérifient la correspondance des identifiants d'événements et des vertex, comparent les
composantes de l'impulsion, reconstruisent theta et phi modulo 360 degrés et testent les distributions
de probabilité attendues.
Les vérifications XY contrôlent aussi l'absence de corrélation entre les échantillons transverses. Les tests
génèrent une nouvelle géométrie et de nouvelles données de sortie dans des répertoires temporaires, de sorte que
chaque cas fonctionne également de manière isolée.

Pour régénérer les images et les paramètres des particules de cette page depuis le dépôt du site web :

```shell
python3 scripts/generate_example_assets.py generator_manipulations
```

Le [guide des ressources]({{ site.baseurl }}/assets/assets.md) du site web décrit les environnements locaux requis.
Voir aussi le [guide du générateur interne]({{ site.baseurl }}/documentation/generator/internal).
