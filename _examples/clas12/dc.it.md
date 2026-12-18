---
layout: default
title: "CLAS12 DC"
permalink: /examples/clas12/dc.html
lang: it
human_reviewed: false
---

# Esempio delle camere a deriva di CLAS12
<hr style="height:4px;border:0;background:#4a90e2;">

<br/>

In che modo le camere a deriva coprono la traiettoria di una particella che esce dal bersaglio?

Esplora la geometria delle camere a deriva di CLAS12 definita in `clas12-systems`.

{% assign example = site.data.examples | where: "title", "DC" | first %}

<br/>

## Avvio rapido

Dal repository `clas12-systems`, crea il database della geometria ed esegui una breve simulazione:

```shell
cd $GEMC_HOME/../clas12-systems/geometry_src/dc
./dc.py
gemc dc.yaml -n=1
```

<br/>

## Geometria

La geometria, mostrata di seguito, è definita in `geometry_src/dc/dc.py` e `geometry_src/dc/geometry.py`.
Il costruttore della geometria delle DC legge i dati dalla factory geometrica locale di coatjava, converte
le regioni e i superlayer delle camere a deriva di CLAS12 in volumi GEMC e li salva in `gemc.db`.

Il volume mondo (un parallelepipedo denominato %%root%%) contiene:

- i volumi madre delle regioni, suddivisi in sei settori e denominati da %%region1_s1%% a %%region3_s6%%
- i volumi dei superlayer, suddivisi in sei settori e denominati da %%sl1_s1%% a %%sl6_s6%%

Visualizzatore interattivo:

{% assign dc_vtksz = "/home/assets/images/examples/dc/dc.vtksz" %}

<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ dc_vtksz }}"
  title="Interactive VTK.js view of the CLAS12 DC geometry"
  width="100%"
  height="620"
  style="border:1px solid #d0d7de; border-radius:1px;"
  loading="lazy">
</iframe>

<br/>

## Lista dei processi fisici

Per impostazione predefinita viene usata `FTFP_BERT`, selezionata nel file YAML con `phys_list: FTFP_BERT`.

{% include notes/physics-list-note.md %}

<br/>

## Generatore

La cinematica delle particelle è definita nel file YAML:

```yaml
gparticle:
  - name: e-
    p: 5000*MeV
    delta_p: 1*GeV
    theta: 25*deg
    delta_theta: 15*deg
    randomThetaModel: cosine
    delta_phi: 180*deg
```

Per maggiori informazioni, consulta anche la [documentazione del generatore interno]( /home/documentation/generator/internal ).

<br/>

## Digitalizzazione

I volumi sensibili dei superlayer utilizzano il plugin di digitalizzazione %%dc%% specifico per CLAS12.
Gli identificatori registrano i numeri di settore, superlayer, strato e filo:

```python
gvolume.digitization = "dc"
gvolume.set_identifier("sector", sector, "superlayer", superlayer, "layer", 1, "wire", 1)
```

<br/>

## Utilizzo

### Costruzione del rivelatore

Usa `geometry_src/dc/dc.py` per costruire il rivelatore. Per impostazione predefinita, la configurazione viene
salvata in un file SQLite denominato `gemc.db`.

Per maggiori informazioni, consulta anche [Costruzione della geometria]( /home/documentation/geometry/geometry_building ).

<br/>

### Esecuzione di GEMC

Usa il file `dc.yaml` per eseguire la simulazione con questa configurazione. Aggiungi `-gui` per avviarla
in modalità interattiva:

```shell
gemc dc.yaml -gui
```

Modifica `dc.yaml` secondo necessità, in particolare per aggiungere particelle, impostare il numero di thread
o modificare l'output.

<br/>

## Simulazione degli eventi

{% include figure.html
src="/assets/images/examples/dc/gemc_view.png"
caption="CLAS12 DC simulation: generated electrons crossing the drift chamber geometry."
%}

<br/>

## Output

L'opzione %%gstreamer%% consente di selezionare i nomi e i formati dei file di output:

```yaml
gstreamer:
  - format: csv
    filename: dc
  - format: hipo
    filename: dc
```

Per maggiori informazioni, consulta anche la [documentazione sull'output]( /home/documentation/output ).


## Creazione di grafici con GEMC Analyzer

Esegui prima GEMC con 2.000 eventi. La configurazione YAML predefinita genera i flussi di dati CSV per GEMC Analyzer.

```shell
gemc dc.yaml -n=2000 -no_field=all -plugin_path=/opt/projects/gemc/clas12-systems/build
```

Traccia il grafico dell'energia totale depositata per hit:

```shell
gemc-analyzer dc_t0_true_info.csv totalEDeposited --kind csv --data true_info
```

![Energia totale depositata per hit nelle DC][dc-analyzer_totEdep]{:width="70%"}

[dc-analyzer_totEdep]: /home/assets/images/examples/dc/analyzer_totEdep.png

Traccia il grafico delle posizioni degli hit riportando y in funzione di x:

```shell
gemc-analyzer dc_t0_true_info.csv --kind csv --data true_info --plot yvsx --bins 80
```

![Posizioni degli hit nelle DC, y in funzione di x][dc-analyzer_yvsx]{:width="70%"}

[dc-analyzer_yvsx]: /home/assets/images/examples/dc/analyzer_yvsx.png

Traccia il grafico del tempo digitalizzato dal TDC:

```shell
gemc-analyzer dc_t0_digitized.csv TDC_TDC --kind csv
```

![Tempo digitalizzato dal TDC nelle DC][dc-analyzer_tdc]{:width="70%"}

[dc-analyzer_tdc]: /home/assets/images/examples/dc/analyzer_tdc.png

## Prove da fare

- Segui un settore dalla prima regione alla terza e identifica i suoi sei superlayer.
- Varia l'angolo polare iniziale e confronta le regioni attraversate dalle tracce ai diversi angoli.
