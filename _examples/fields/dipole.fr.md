---
layout: default
title: "Dipole Field"
permalink: /examples/fields/dipole.html
lang: fr
human_reviewed: false
---

# Exemple de champ dipolaire
<hr style="height:4px;border:0;background:#4a90e2;">

Cet exemple affiche un champ dipolaire transverse idéal issu de `gmultipoles`. Il permet de vérifier
l'association du champ à un volume unique et les options d'affichage des lignes de champ au démarrage.

{% assign example = site.data.examples | where: "title", "Dipole Field" | first %}

<br/>

## Démarrage rapide

Copiez l'exemple dans votre répertoire courant, construisez la base de données de géométrie et ouvrez
l'affichage du champ :

{% include notes/example-copy-note.md example="fields/dipole" %}

```shell
gemc-example fields/dipole
cd dipole
./dipole.py
gemc dipole.yaml -gui
```

<br/>

## Géométrie

La géométrie est définie dans `dipole.py`. Le volume monde %%root%% contient une boîte transparente,
%%dipole_field_box%%, dont la propriété %%mfield%% est définie sur %%dipole%%.

<br/>

## Définition du champ

Le fichier YAML définit un dipôle de 2 T tourné de 30 degrés autour de l'axe z :

```yaml
gmultipoles:
  - name: dipole
    pole_number: 2
    strength: 2
    rotaxis: z
    rotation_angle: "30*deg"
```

Les options d'affichage demandent 80 lignes de champ ainsi que les arêtes de la géométrie auxiliaire :

```yaml
show_field_lines: 80
show_auxiliary_edges: true
```

<br/>

## Affichage du champ

{% include figure.html
src="/assets/images/examples/dipole/gemc_view.png"
caption="Dipole field display: a transparent field box with ideal transverse field lines."
%}

<br/>

## Utilisation

Le fichier `dipole.yaml` définit `n: 0` ; aucune commande `/run/beamOn` n'est donc nécessaire pour cette scène.
Ajoutez `-fieldAt` pour examiner le champ configuré en un point :

```shell
gemc dipole.yaml -fieldAt="0*cm 0*cm 0*cm"
```
