---
layout: default
title: "Simple flux"
permalink: /examples/basic/simple_flux.html
lang: it
human_reviewed: false
---

# Semplice rivelatore di flusso
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

Quali particelle attraversano un piano posto a valle di un bersaglio di idrogeno liquido?

Usa un rivelatore %%flux%% per registrare le particelle e confrontarne le tracce con gli hit digitalizzati.

{% assign example = site.data.examples | where: "title", "Simple Flux" | first %}

Puoi eseguire questo esempio nel browser: [![{{ example.title }}]({{ example.badge }})]({{ example.binder }}){:target="_blank" rel="noopener noreferrer"} 

<br/>

## Avvio rapido

Copia l'esempio nella directory corrente.
Per creare la geometria, simulare 10 eventi e produrre i file di output in formato ROOT e CSV:

```shell
gemc-example basic/simple_flux
cd simple_flux
./simple_flux.py
gemc simple_flux.yaml -n=10
```

<br/>

## Geometria

La geometria, mostrata di seguito, è definita in `simple_flux.py`.

Il volume mondo (un parallelepipedo denominato %%root%%) contiene:

- %%target%%, un bersaglio cilindrico di idrogeno liquido (%%G4_lH2%%)
- %%FluxPlane%%, un parallelepipedo d'aria (%%G4_AIR%%) a cui è assegnata la digitalizzazione %%flux%%


Visualizzatore interattivo:

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}/assets/images/examples/simple_flux/simple_flux.vtksz"
  title="Interactive VTK.js view of the simple_flux geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>


<br/>

## Lista dei processi fisici

La lista predefinita è `QBBC`, selezionata nel file YAML tramite `phys_list: QBBC`.

{% include notes/physics-list-note.md %}

<br/>


## Generatore

La cinematica delle particelle è definita nel file YAML:

```yaml
gparticle:
  - name: proton
    p: 2000*MeV
    vz: -3*cm
    delta_vx: 0.1*cm
    delta_vy: 0.1*cm
    multiplicity: 10
```

Per maggiori informazioni, consulta anche la [documentazione del generatore interno]( /home/documentation/generator/internal ).

<br/>


## Digitalizzazione

La sensibilità di %%FluxPlane%% è definita in `simple_flux.py` tramite la digitalizzazione %%flux%%
(una delle routine predefinite di GEMC), con l'identificatore %%flux_plane = 1%%.

```python
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
```

In questo caso, %%identifier%% contiene un solo nome: %%flux_plane%%.

Per maggiori informazioni, consulta la [documentazione di Flux]( /home/documentation/sensitivity/flux ).


Oltre alle variabili digitalizzate, nel flusso di output vengono salvati i dati di verità Monte Carlo.

{% include notes/true_info-note.md %}


<br/>

## Utilizzo

### Costruzione del rivelatore

Usa lo script Python `simple_flux.py` per costruire il rivelatore. Per impostazione predefinita, la configurazione
viene salvata in un file SQLite denominato `gemc.db`. Le opzioni da riga di comando consentono di specificare
il tipo di database, le varianti e il numero di run.

Per maggiori informazioni, consulta anche [Costruzione della geometria]( /home/documentation/geometry/geometry_building ).


<br/>

### Esecuzione di GEMC

Usa il file `simple_flux.yaml` per eseguire la simulazione con questa configurazione. Aggiungi `-gui` per
avviare la modalità interattiva:

```shell
gemc simple_flux.yaml -gui
```

Modifica `simple_flux.yaml` secondo necessità, in particolare per aggiungere particelle, impostare il numero
di thread o modificare l'output.

<br/>

## Simulazione degli eventi

{% include figure.html
src="/assets/images/examples/simple_flux/gemc_view.png"
caption="Simple flux simulation: proton tracks traversing the flux detector volumes."
%}

<br/>

## Output

L'opzione %%gstreamer%% consente di selezionare i nomi dei file di output e il formato:

```yaml
gstreamer:
  - format: csv
    filename: simple_flux
```

Poiché la digitalizzazione %%flux%% avviene evento per evento, GEMC produrrà un file di output per ogni thread.
Per unire i file ROOT, puoi usare `hadd`.


Per maggiori informazioni, consulta anche la [documentazione sull'output]( /home/documentation/output ).


<br/>

## Creazione di grafici con GEMC Analyzer

Esegui prima GEMC con 10.000 eventi. La configurazione YAML predefinita genera i flussi CSV per l'analizzatore.

```shell
gemc simple_flux.yaml -n=10000
```

Crea un grafico dell'energia totale depositata per hit:

```shell
gemc-analyzer simple_flux_t0_digitized.csv totEdep --kind csv
```

![simple_flux: energia totale depositata per hit][simple_flux-analyzer_totEdep]{:width="70%"}

[simple_flux-analyzer_totEdep]: /home/assets/images/examples/simple_flux/analyzer_totEdep.png

Crea un grafico dell'energia vera associata alla traccia della particella:

```shell
gemc-analyzer simple_flux_t0_true_info.csv E --kind csv --data true_info
```

![simple_flux: energia vera associata alla traccia della particella][simple_flux-analyzer_true_energy]{:width="70%"}

[simple_flux-analyzer_true_energy]: /home/assets/images/examples/simple_flux/analyzer_true_energy.png

## Prove da fare

- Allontana il piano dal bersaglio mantenendolo all'interno del volume mondo. Confronta il numero di
  attraversamenti a parità di fascio.
- Confronta i tipi di particelle registrati nelle due posizioni.
