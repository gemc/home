---
layout: default
title: "Generator manipulations"
permalink: /examples/basic/generator_manipulations.html
lang: fr
human_reviewed: false
---

# Manipulations du générateur
<hr style="height:4px;border:0;background:#4a90e2;">

Comment répartir des particules sur une cible ou faire varier leurs directions ?

Utilisez GEMC 0.5 ou une version ultérieure pour ces exemples.
Consultez le [guide d'installation]({{ site.baseurl }}/installation/) pour l'exécutable et l'environnement Python.

Onze cartes de pilotage indépendantes isolent le lissage du vertex, les angles fixes et l'échantillonnage
angulaire.
Chacune génère un geantino de 1 GeV à l'intérieur de la même petite cible tubulaire pour représenter un
événement de cible.
Les graphiques ci-dessous proviennent de simulations récentes :
5 000 tirages par carte, vérifiés par rapport aux enregistrements des particules générées avant le tracé.
Chaque cas inclut également sa propre vue GEMC de 100 événements.

{% assign source = "https://github.com/gemc/src/tree/main/examples/basic/generator_manipulations" %}
{% assign source_files = source | replace: "/tree/", "/blob/" %}
{% assign cases = site.data.generator_cases %}

[Parcourir l'exemple source]({{ source }}), y compris la géométrie, les cartes YAML complètes et les
vérifications automatisées.

## Démarrage rapide

Copiez l'exemple depuis votre installation GEMC et générez sa géométrie ASCII :

```shell
gemc-example basic/generator_manipulations
cd generator_manipulations
python generator_manipulations.py -f ascii
gemc uniform_z.yaml -gui
```

Générez des événements avec la commande beam-on de l'interface graphique, puis ouvrez l'Analyzer. Les cartes de
lissage XY préparent un graphique 2D Y-en-fonction-de-X. Le lissage Z et les angles fixes préparent trois
histogrammes ; les autres cartes préparent quatre graphiques.
Toutes les cartes activent l'accumulation entre les appels beam-on. Qt Charts est requis pour l'Analyzer de
l'interface graphique.
Exécutez n'importe quelle carte sans %%-gui%% pour produire à la place un échantillon CSV de 5 000 événements
avec une graine fixée :

```shell
gemc uniform_z.yaml
```

Chaque carte possède son propre préfixe de sortie. Par exemple, %%uniform_z%% produit les flux CSV d'informations
générées et véritables utilisés pour vérifier que la cible enregistre exactement les vertex qui ont été tirés.

## Géométrie et grandeurs enregistrées

Le monde sous vide contient un tube d'hydrogène liquide, centré à l'origine, d'un rayon de 25 mm et d'une
longueur totale de 40 mm, affiché avec une opacité de 20 % afin de garder les trajectoires visibles à travers
lui.
Sa sensibilité %%flux%% enregistre les particules qui y prennent naissance. Le lissage représente les vertex de
production des événements de cible.
Les geantinos ne diffusent pas et ne créent pas de particules secondaires ; %%recordZeroEdep: true%% conserve
leurs hits dans la cible.
Cela donne un hit par particule tirée pour ces configurations.

{% include figure.html
src="/assets/images/examples/generator_manipulations/gemc_view.png"
alt="Geantinos prenant naissance à des vertex lissés à l'intérieur de la cible cylindrique transparente"
caption="La cible tubulaire partagée avec 100 événements issus de la carte uniform-Z, rendue par GEMC."
%}

{% assign vtk = "/assets/images/examples/generator_manipulations/generator_manipulations.vtksz" %}
<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ vtk }}"
  title="Vue interactive de la cible tubulaire"
  width="100%" height="420" loading="lazy"
  style="border:1px solid #d0d7de;">
</iframe>

Les graphiques de vertex utilisent %%vx%%, %%vy%% et %%vz%% issus des informations véritables de la cible, en
mm. Ce sont les vertex de trace d'origine. Les champs %%avgx%%, %%avgy%% et %%avgz%% décrivent quant à eux les
positions à l'intérieur de la cible.
Les graphiques angulaires utilisent les composantes de l'impulsion préservées %%px%%, %%py%% et %%pz%%, en
MeV/c.

Les figures du site web utilisent les fonctions de tracé de l'Analyzer `pygemc` avec les variables et la
disposition définies dans le bloc %%ganalysis%% de chaque carte. Ce sont des tracés hors ligne des mêmes champs
de données que ceux affichés dans l'interface graphique. Les figures de lissage Z du site web placent X et Y
au-dessus d'un histogramme Z couvrant les deux colonnes ; la figure des angles fixes utilise une rangée de trois
histogrammes. L'interface graphique utilise sa disposition à panneau unique ou à quatre emplacements.

## Cas de vertex

Les cartes de lissage utilisent le centre déplacé (2, -3, 0) mm pour montrer que des décalages aléatoires sont
ajoutés à la position nominale. Le lissage Z utilise theta = 90 degrés ; les lissages XY et sphère utilisent
theta = 45 degrés.
Toutes les cartes de lissage de vertex utilisent phi = 90 degrés.
Les lissages XY uniforme et gaussien font varier indépendamment les deux coordonnées transverses et affichent
des cartes 2D Y-en-fonction-de-X. Des cartes distinctes uniform-Z et Gaussian-Z isolent l'étalement
longitudinal.

- %%uniform%% : chaque %%delta_vx%%, %%delta_vy%% ou %%delta_vz%% non nul est une demi-largeur autour de son
  centre.
- %%gaussian%% : chaque delta est un écart-type. Les fenêtres de tracé unidimensionnelles montrent cinq sigma ;
  ces limites d'affichage ne tronquent pas la génération. Le lissage Z gaussien utilise sigma = 3 mm, de sorte
  que la demi-longueur de la cible contient plus de six sigma. Les queues gaussiennes sont non bornées ; la
  contenance des échantillons avec graine fixée est vérifiée.
- %%sphere%% : les points sont uniformément répartis dans une sphère de rayon
  %%sqrt(delta_vx^2 + delta_vy^2 + delta_vz^2)%%. Des étalements (1, 2, 2) mm donnent un rayon de 3 mm, plutôt
  que trois axes d'ellipsoïde. Les projections sur les coordonnées sont paraboliques et la CDF radiale est
  %%(r/R)^3%%.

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
Le modèle %%cosine%% est uniforme en cos(theta) dans theta +/- delta_theta, donnant une densité proportionnelle
à sin(theta), restreinte à [0, 180] degrés.
Les cartes de lissage de theta utilisent %%delta_theta: 20*deg%% et un theta nominal = 2 degrés.
L'échantillonnage uniforme couvre [-18, 22] degrés ; l'échantillonnage gaussien a une moyenne de 2 degrés et un
sigma de 20 degrés. Un theta négatif inverse l'impulsion transverse : l'angle polaire reconstruit est positif ou
nul, avec un azimut décalé de 180 degrés.
L'échantillonnage cosinus couvre [0, 22] degrés car ses tirages sont restreints aux angles polaires physiques.
Phi utilise toujours un échantillonnage uniforme de demi-largeur %%delta_phi%% ; il n'y a pas de
%%randomPhiModel%%.

Pour une impulsion p, les composantes attendues sont :

```text
px = p sin(theta) cos(phi)
py = p sin(theta) sin(phi)
pz = p cos(theta)
```

La carte à theta et phi fixes règle les deux angles à 3 et 45 degrés, respectivement, et n'affiche que les trois
histogrammes d'impulsion. Les theta uniforme, gaussien et cosinus montrent %%px%% en vertical par rapport à
%%pz%% en horizontal dans leurs graphiques 2D. Le cas du theta cosinus donne également une distribution %%pz%%
plate. Un theta fixe avec un étalement en phi trace un arc dans la projection %%px%%/%%py%%. Le cas de bouclage
franchit 360 degrés sans discontinuité d'impulsion.
Les angles du banc généré sont stockés en radians ; les cartes de pilotage utilisent des degrés explicites.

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

Les vérifications exigent que chaque vertex se trouve à l'intérieur de la cible et qu'il y ait un hit de cible
par tirage. Elles font correspondre les identifiants d'événement et les vertex, comparent les composantes de
l'impulsion, reconstruisent theta et phi modulo 360 degrés, et testent les distributions de probabilité
attendues.
Les vérifications XY confirment également que les échantillons transverses ne sont pas corrélés. Les tests
génèrent une géométrie et une sortie fraîches dans des répertoires temporaires, de sorte que chaque cas
fonctionne aussi de manière isolée.

Pour régénérer les images et les paramètres de particule de cette page à partir du dépôt du site web :

```shell
python3 scripts/generate_example_assets.py generator_manipulations
```

Le [guide des assets]({{ site.baseurl }}/assets/assets.md) du site web documente les environnements locaux
requis.
Voir aussi le [guide interne du générateur]({{ site.baseurl }}/documentation/generator/internal).

## Choses à essayer

- Comparez les distributions uniforme et gaussienne des positions de départ le long de l'axe du faisceau.
- Gardez le point de départ fixe et faites varier l'angle d'émission. Comparez les traces obtenues.
