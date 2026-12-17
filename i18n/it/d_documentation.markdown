---
layout: default
title: "Documentazione"
permalink: /documentation/
lang: it
human_reviewed: false
---

<!-- Upcoming with the next release -->

## Cosa vorresti fare?

- [Eseguire la mia prima simulazione](/home/documentation/quickstart/) o [installare GEMC](/home/installation/)
- [Costruire una geometria](/home/documentation/geometry/geoQuickstart) oppure
  [importare un modello CAD](/home/documentation/geometry/cad_imports)
- [Definire un materiale](/home/documentation/materials/materials)
- [Scegliere una sorgente di particelle](/home/documentation/generator/internal)
- [Calcolare la dose assorbita](/home/documentation/sensitivity/dosimeter/)
- [Registrare le particelle che attraversano una superficie](/home/documentation/sensitivity/flux)
- [Visualizzare le traiettorie delle particelle](/home/documentation/gui/gui_quickstart/)
- [Salvare i risultati della simulazione](/home/documentation/output/)
- [Analizzare i miei risultati in Python](/home/documentation/api/analyzer)

GEMC gestisce i dettagli di programmazione necessari per eseguire Geant4. Sei comunque tu a scegliere i
[modelli fisici](/home/documentation/physics/physics) e a decidere come verificare i tuoi risultati.
Quando possibile, confronta la tua simulazione con misure sperimentali o con un calcolo che ritieni affidabile.

## Documentazione di riferimento per argomento

{% include directory.html data=site.data.documentation columns=5 section_breaks=4 link_target="_self" %}
