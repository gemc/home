---
layout: default
title: "Solenoid ASCII Field Map"
permalink: /examples/fields/solenoid.html
lang: it
human_reviewed: false
---

# Esempio di mappa di campo ASCII di un solenoide
<hr style="height:4px;border:0;background:#4a90e2;">

Questo esempio mostra una mappa di campo ASCII cilindrica caricata tramite il plugin di campo `asciimap`.
Il file della mappa è volutamente piccolo, così l'esempio è facile da esaminare e modificare.

{% assign example = site.data.examples | where: "title", "Solenoid ASCII Field Map" | first %}

<br/>

## Avvio rapido

Copia l'esempio nella directory corrente, crea il database della geometria e apri la visualizzazione del campo:

{% include notes/example-copy-note.md example="fields/solenoid" %}

```shell
gemc-example fields/solenoid
cd solenoid
./solenoid.py
gemc solenoid.yaml -gui
```

<br/>

## Geometria

La geometria è definita in `solenoid.py`. Il volume mondo %%root%% contiene un tubo trasparente,
%%solenoid_field_tube%%, con la proprietà %%mfield%% impostata a %%solenoid%%.

<br/>

## Definizione del campo

Il file YAML carica `solenoid_map.txt` come mappa ASCII cilindrica-z:

```yaml
gfields:
  - name: solenoid
    type: asciimap
    symmetry: cylindrical-z
    map: solenoid_map.txt
    field_unit: T
    interpolation: linear
    coordinate1: "transverse,   4, 0*m, 3*m"
    coordinate2: "longitudinal, 7, -3*m, 3*m"
```

Le prime due colonne della mappa sono %%transverse%% e %%longitudinal%%. Le due colonne successive sono le
componenti trasversale e longitudinale del campo in tesla.

<br/>

## Visualizzazione del campo

{% include figure.html
src="/assets/images/examples/solenoid/gemc_view.png"
caption="Solenoid ASCII-map display: a transparent tube with field lines from a cylindrical map."
%}

<br/>

## Utilizzo

Il file `solenoid.yaml` imposta `n: 0`, quindi non è necessario alcun `/run/beamOn` per questa scena di
visualizzazione. Aggiungi `-fieldAt` per esaminare il campo configurato in un punto:

```shell
gemc solenoid.yaml -fieldAt="1*m 0*m 0*m"
```
