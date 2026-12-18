---
layout: default
title: "PyVista Geometry Visualization"
permalink: /examples/basic/pyvista.html
lang: it
human_reviewed: false
---

# Visualizzazione della geometria con PyVista
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

I componenti del tuo rivelatore si incastrano come previsto?

GEMC usa [PyVista](https://docs.pyvista.org/) per visualizzare la geometria del rivelatore direttamente da Python.
La geometria può essere visualizzata in modo interattivo, esportata come file `.vtksz` per la visualizzazione
sul web oppure salvata come screenshot. Consulta la [documentazione dell'API di PyVista](/home/documentation/api/pyvista_api)
per una descrizione completa dell'API.

<br/>

## Avvio rapido

Copia l'esempio nella directory corrente:

```shell
gemc-example basic/pyvista
cd pyvista
./gemc_pyvista.py
```

Per visualizzare un'anteprima interattiva della geometria (si apre una finestra di PyVista):

```shell
./gemc_pyvista.py -pv
```

<br/>

## Geometria

L'esempio definisce quattro volumi in `pyvista_basic_shapes.py`: un contenitore trasparente a forma di scatola,
un cilindro pieno, una sfera e una piccola scatola ruotata all'interno del contenitore.

Visualizzatore interattivo:

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/pyvista/pyvista.vtksz"
  title="Interactive VTK.js view of the pyvista geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## Utilizzo

### Costruzione della geometria

```shell
./gemc_pyvista.py
```

{% include notes/python-api-note.md %}

<br/>

### Esecuzione di GEMC

```shell
gemc pyvista.yaml -n=10
```

Aggiungi `-gui` per l'esecuzione interattiva.

## Cose da provare

- Ruota l'anteprima e verifica la posizione di ciascuna forma da due diverse angolazioni.
- Modifica l'opacità di un volume esterno. Riesci a vedere le parti al suo interno?
