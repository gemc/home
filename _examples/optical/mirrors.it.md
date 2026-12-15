---
layout: default
title: "Mirrors"
permalink: /examples/optical/mirrors.html
lang: it
human_reviewed: false
---

# Esempio con specchi
<hr style="height:4px;border:0;background:#4a90e2;">

Questo esempio illustra le superfici ottiche di GEMC (gli "specchi"). Tre elettroni identici da 1 GeV
attraversano un radiatore gassoso a basso indice di rifrazione, ciascuno diretto verso il centro di una
lastra riflettente. I fotoni Cherenkov rimangono in uno stretto cono in avanti attorno a ciascun
elettrone e incidono sulla lastra corrispondente. Ogni lastra illustra una diversa definizione di
specchio:

* %%polished_metal%% - superficie di tipo skin `dielectric_metal` / `polished` / `unified` con una
  tabella di riflettività esplicita: un tipico specchio con rivestimento metallico;
* %%rough_metal%% - la stessa superficie di tipo skin con finitura `ground`: la riflessione si
  distribuisce in un lobo speculare (%%specularlobe%% = 1) la cui sfocatura è determinata da %%sigmaAlpha%%;
* %%semi_transparent%% - uno specchio semiriflettente definito come **superficie di confine** tra il
  radiatore e la sua lastra: il 60% dei fotoni viene riflesso, il 30% viene trasmesso attraverso la
  lastra (%%transmittance%%) e il 10% viene assorbito.

Ogni lastra riflette i fotoni verso il proprio pannello rivelatore di fotoni a monte, che usa la
digitizzazione %%gPhotonDetector%% ed è rappresentato nel colore dello specchio corrispondente.
I pannelli sono quindi soggetti a condizioni identiche e cambia solo la riflessione. Un quarto pannello
conta i fotoni trasmessi dopo che hanno attraversato un ampio spazio dietro la lastra semitrasparente.
Conteggi relativi tipici dei fotoni (pannello piano = 1):

| Pannello | Superficie | Conteggio relativo |
|---|---|---|
| piano (dorato) | lucidata, R = 0.90 | 1.00 |
| ruvido (rosso pomodoro) | lobo speculare, sigmaAlpha = 0.03 | circa 0.99 (immagine sfocata, lieve perdita) |
| semi (blu) | riflessione, R = 0.60 | circa 0.69 (= 0.60 / 0.90) |
| posteriore (blu) | trasmissione, T = 0.30 | circa 0.37 (= 0.30 / 0.90) |

<br/>

## Avvio rapido

Copia l'esempio nella directory corrente.
Per creare la geometria, simulare 10 eventi e produrre i file di output CSV:

{% include notes/example-copy-note.md example="optical/mirrors" %}

```shell
gemc-example optical/mirrors
cd mirrors
./mirrors.py
gemc mirrors.yaml -n=10
```

<br/>

## Geometria

La geometria è definita in `mirrors.py`. Il volume mondo %%root%% contiene un radiatore gassoso di 1 m^3
(%%radiatorGas%%, un gas dimostrativo con indice di rifrazione pari a circa 1.001). All'interno del radiatore:

* tre lastre sottili a metà del radiatore: due lastre di alluminio con gli specchi di tipo skin e la
  lastra semitrasparente, costituita dal gas del radiatore affinché i fotoni trasmessi proseguano
  indisturbati, alla quale si applica la superficie di confine %%semi_transparent%%;
* tre pannelli rivelatori di fotoni a monte, ciascuno allineato con una lastra e rappresentato nel
  colore dello specchio corrispondente, che raccolgono i fotoni riflessi da quella lastra;
* un lungo spazio di trasmissione dietro la lastra semitrasparente, riempito con un vuoto ottico
  (indice di rifrazione 1), così che l'elettrone non emetta luce Cherenkov in questo spazio e i
  fotoni trasmessi siano visibili mentre lo attraversano;
* un quarto pannello all'estremità dello spazio, che raccoglie i fotoni trasmessi.

Visualizzatore interattivo:

{% assign mirrors_vtk = "/assets/images/examples/mirrors/mirrors.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ mirrors_vtk }}"
  title="Interactive VTK.js view of the mirrors geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

{% include figure.html
src="/assets/images/examples/mirrors/gemc_view.png"
caption="Mirrors simulation with 1 generated event."
%}

<br/>

## Definizioni degli specchi

Ogni specchio è un `GMirror` pubblicato insieme alla geometria:

```python
polished = GMirror("polished_metal")
polished.type = "dielectric_metal"
polished.finish = "polished"
polished.model = "unified"
polished.border = "SkinSurface"
polished.photonEnergy = "2.0*eV 3.0*eV 4.0*eV 5.0*eV 6.0*eV"
polished.reflectivity = "0.90 0.90 0.89 0.88 0.87"
polished.publish(cfg)
```

e i volumi vi fanno riferimento per nome:

```python
plate.mirror = "polished_metal"
```

Consulta la [documentazione sugli specchi](/home/documentation/optical/mirrors) per la descrizione completa
dei campi.

<br/>

## Fisica

Il file di configurazione abilita la fisica ottica:

```yaml
phys_list: FTFP_BERT + G4OpticalPhysics
```

L'esecuzione dell'esempio stampa le superfici create da GEMC:

```text
G4World: created optical surface <mirrors/polished_metal> type <dielectric_metal>,
finish <polished>, model <unified>
G4World: created 3 optical surfaces, attached to 2 skin and 1 border logical surfaces
```


## Grafici con GEMC Analyzer

Esegui prima GEMC con 10 eventi. Il file YAML predefinito scrive i flussi CSV dell'analizzatore.

```shell
gemc mirrors.yaml -n=10
```

### y in funzione di x per pannello

I grafici seguenti suddividono le posizioni degli hit dei fotoni ottici per %%panel%%. Il pannello
posteriore che rileva i fotoni trasmessi è mostrato in un grafico separato da quello dei fotoni riflessi
dalla lastra semitrasparente. Il conteggio mostrato in ciascuna immagine è il numero di righe selezionate
dal flusso dei dati di verità della simulazione.

| | |
|:---:|:---:|
| ![y in funzione di x del pannello piano][mirrors-flat-panel-yvsx] | ![y in funzione di x del pannello ruvido][mirrors-rough-panel-yvsx] |
| pannello dei fotoni riflessi dallo specchio piano<br>conteggi = 2,445 | pannello dei fotoni riflessi dallo specchio ruvido<br>conteggi = 2,269 |
| ![y in funzione di x del pannello semi][mirrors-semi-panel-yvsx] | ![y in funzione di x del pannello posteriore][mirrors-back-panel-yvsx] |
| pannello dei fotoni riflessi dallo specchio semitrasparente<br>conteggi = 1,681 | pannello posteriore dei fotoni trasmessi<br>conteggi = 918 |

[mirrors-flat-panel-yvsx]: /home/assets/images/examples/mirrors/flat_panel_y_vs_x.png
[mirrors-rough-panel-yvsx]: /home/assets/images/examples/mirrors/rough_panel_y_vs_x.png
[mirrors-semi-panel-yvsx]: /home/assets/images/examples/mirrors/semi_panel_y_vs_x.png
[mirrors-back-panel-yvsx]: /home/assets/images/examples/mirrors/back_panel_y_vs_x.png
