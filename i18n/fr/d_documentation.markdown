---
layout: default
title: "Documentation"
permalink: /documentation/
lang: fr
human_reviewed: false
---

<!-- Upcoming with the next release -->

## Que souhaitez-vous faire ?

- [Lancer ma première simulation](/home/documentation/quickstart/) ou [installer GEMC](/home/installation/)
- [Construire une géométrie](/home/documentation/geometry/geoQuickstart) ou
  [importer un modèle CAO](/home/documentation/geometry/cad_imports)
- [Définir un matériau](/home/documentation/materials/materials)
- [Choisir une source de particules](/home/documentation/generator/internal)
- [Calculer la dose absorbée](/home/documentation/sensitivity/dosimeter/)
- [Enregistrer les particules traversant une surface](/home/documentation/sensitivity/flux)
- [Visualiser les trajectoires des particules](/home/documentation/gui/gui_quickstart/)
- [Enregistrer les résultats de la simulation](/home/documentation/output/)
- [Analyser mes résultats en Python](/home/documentation/api/analyzer)

GEMC prend en charge les détails de programmation liés à l’exécution de Geant4. Vous gardez le choix des
[modèles physiques](/home/documentation/physics/physics) et de la méthode de vérification de vos résultats.
Dans la mesure du possible, comparez votre simulation à des mesures ou à un calcul que vous jugez fiable.

## Documentation de référence par thème

{% include directory.html data=site.data.documentation columns=5 section_breaks=4 link_target="_self" %}
