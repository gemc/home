---
layout: default
title: "Boolean Solids"
permalink: /examples/basic/boolean_solids.html
lang: it
human_reviewed: false
---

# Esempio di Solidi Booleani
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

Come si può ricavare un foro in una piastra o formare una lente a partire da due sfere?

Combina forme più semplici tramite sottrazione, unione e intersezione per costruire una piastra, una croce e una lente.

<br/>

## Avvio rapido

Copia l'esempio nella tua directory corrente.
Per creare la geometria ed eseguire 10 eventi:

```shell
gemc-example basic/boolean_solids
cd boolean_solids
./boolean_solids.py
gemc boolean_solids.yaml -n=10
```

<br/>

## Geometria

La geometria è definita in `boolean_solids.py`.

Il mondo (una scatola chiamata %%root%%) contiene tre volumi booleani visibili:

| Volume | Operazione | Componenti |
|--------|-----------|------------|
| %%plate_with_hole%% | sottrazione | %%plate_box - plate_hole%% |
| %%cross%% | unione | %%bar + bar_rotated%% |
| %%lens%% | intersezione | %%sphere_one * sphere_two%% |

I volumi componenti usano il materiale speciale %%Component%%. Definiscono gli operandi dell'espressione
booleana ma non vengono posizionati come volumi di rivelatore visibili. I volumi booleani risultanti
vengono posizionati come qualsiasi altro `GVolume`, con il proprio materiale, colore, posizione e rotazione.

Visualizzatore interattivo:

{% assign boolean_solids_vtksz = "/assets/images/examples/boolean_solids/boolean_solids.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ boolean_solids_vtksz }}"
  title="Interactive VTK.js view of the boolean solids geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## Espressioni Booleane

Un solido booleano si seleziona assegnando %%solidsOpr%%:

```python
plate.solidsOpr = 'plate_box - plate_hole'
cross.solidsOpr = 'bar + bar_rotated'
lens.solidsOpr = 'sphere_one * sphere_two'
```

Il primo operando viene valutato nella propria origine. Il secondo operando usa la propria posizione e
rotazione relative al primo operando. Ad esempio, %%plate_hole%% viene spostato di 30 mm prima di essere
sottratto da %%plate_box%%, in modo che il foro risulti decentrato.

<br/>

## Generatore

La cinematica delle particelle è definita nel file YAML:

```yaml
gparticle:
  - name: e-
    p: 500*MeV
    theta: 90*deg
    vx: -40*cm
    delta_vx: 12*cm
    randomVertexModel: uniform
```

Vedi anche la [Documentazione del Generatore Interno]( /home/documentation/generator/internal ) per maggiori informazioni.

<br/>

## Utilizzo

### Costruzione del rivelatore

Usa lo script Python `boolean_solids.py` per costruire il rivelatore. Per impostazione predefinita, la
configurazione viene salvata in un file SQLite chiamato `gemc.db`.

```shell
./boolean_solids.py
```

Vedi anche la [Costruzione della Geometria]( /home/documentation/geometry/geometry_building ) per maggiori informazioni.

<br/>

### Esecuzione di GEMC

Il file `boolean_solids.yaml` può essere usato per eseguire la configurazione. Aggiungi `-gui` per eseguire in modo interattivo:

```shell
gemc boolean_solids.yaml -gui
```

<br/>

## Esecuzione degli Eventi

{% include figure.html
src="/assets/images/examples/boolean_solids/gemc_view.png"
caption="Boolean solids simulation: electrons crossing the subtraction, union, and intersection volumes."
%}

## Cose da provare

- Cambia il raggio del foro ed esamina la piastra dalla direzione del fascio.
- Avvicina tra loro i centri delle due sfere. Come cambia la loro intersezione?
