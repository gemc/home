---
layout: default
title: "Constant Field"
permalink: /examples/fields/constant.html
lang: it
human_reviewed: false
---

# Esempio di campo costante
<hr style="height:4px;border:0;background:#4a90e2;">

Questo esempio di campo mostra un campo magnetico longitudinale uniforme usando `gmultipoles`. È una
scena minimale per verificare la visualizzazione delle linee di campo senza simulare eventi.

{% assign example = site.data.examples | where: "title", "Constant Field" | first %}

<br/>

## Avvio rapido

Copia l'esempio nella directory corrente, costruisci il database della geometria e apri la visualizzazione del campo:

{% include notes/example-copy-note.md example="fields/constant" %}

```shell
gemc-example fields/constant
cd constant
./constant.py
gemc constant.yaml -gui
```

<br/>

## Geometria

La geometria è definita in `constant.py`. Il volume mondo %%root%% contiene una scatola trasparente,
%%constant_field_box%%, con la proprietà %%mfield%% impostata su %%constant%%.

<br/>

## Definizione del campo

Il file YAML definisce un campo uniforme longitudinale tramite `gmultipoles`:

```yaml
gmultipoles:
  - name: constant
    pole_number: 2
    strength: 1
    rotaxis: z
    longitudinal: true
```

Le opzioni di visualizzazione richiedono 30 linee di campo e gli spigoli ausiliari della geometria:

```yaml
show_field_lines: 30
show_auxiliary_edges: true
```

<br/>

## Visualizzazione del campo

{% include figure.html
src="/assets/images/examples/constant/gemc_view.png"
caption="Constant field display: a transparent box with uniform field lines."
%}

<br/>

## Utilizzo

Il file `constant.yaml` imposta `n: 0`, quindi non è necessario alcun `/run/beamOn` per questa scena di
visualizzazione. Aggiungi `-fieldAt` per ispezionare il campo configurato in un punto:

```shell
gemc constant.yaml -fieldAt="0*cm 0*cm 0*cm"
```
