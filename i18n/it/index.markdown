---
layout: default
permalink: /
lang: it
human_reviewed: false
---

{% include gemc-logo.svg %}

<br/>

## Rendere più accessibili le simulazioni con Geant4


**GEMC** semplifica l'uso del toolkit [Geant4](https://geant4.web.cern.ch) per lo studio delle
interazioni delle particelle e delle radiazioni con la materia. Il suo framework
è progettato per gestire configurazioni sperimentali complesse in modo intuitivo.

Gli utenti descrivono la geometria in Python, specificano le particelle da generare
e selezionano le grandezze da registrare per l'analisi.  
La simulazione vera e propria viene poi eseguita da codice C++ compilato che utilizza il toolkit Geant4.

[Prova un esempio nel tuo browser](#try-gemc-in-your-browser) ·
[Per iniziare](/home/documentation/quickstart/) · [Esplora gli esempi](/home/examples/)


<br/>

## Come funziona

Le seguenti 10 righe di codice consentono di misurare la dose assorbita in un cubo d'aria di 5 cm di lato.

```python
detector = GVolume("AirDosimeter")
detector.mother = "root"
detector.description = "Dosimeter #22"
detector.make_box(2.5, 2.5, 2.5, "cm")  # Half the length of each side
detector.material = "G4_AIR"
detector.color = "FAFAD2"
detector.set_position(0, 0, 10, "mm")

detector.digitization = "dosimeter"
detector.set_identifier("dosimeter", 22)
detector.publish(cfg)
```


Con queste definizioni, GEMC esegue per te le seguenti operazioni:


| Cosa fa GEMC                      | Come funziona in Geant4                                                                                 |
|-----------------------------------|--------------------------------------------------------------------------------------------------------|
| Costruisce e posiziona il cubo    | `DetectorConstruction::Construct()` crea il materiale, il solido, il volume logico e il volume fisico. |
| Definisce un rivelatore sensibile | `GSensitiveDetector` eredita da `G4VSensitiveDetector`.                                             |
| Associa il rivelatore al cubo     | `ConstructSDandField()` lo assegna al volume logico.                                              |
| Registra i depositi di energia    | `ProcessHits()` aggiorna un oggetto `GHit` derivato da `G4VHit`.                                         |
| Calcola la dose                   | Le azioni `Event` e `Run` combinano i contributi di tutti i thread.                                      |
| Salva i risultati                 | Il plugin di output selezionato scrive l'ID del rivelatore, l'energia depositata e la dose.          |
{: .zebra}


[Vedi l'esempio di base B1](/home/examples/basic/b1) ·
[Esplora l'output del dosimetro](/home/documentation/sensitivity/dosimeter/)

<br/>


## Ambiti di applicazione

- **Radiazioni e medicina.** Esempio: [Misurare la radiazione assorbita da un organo](/home/examples/basic/cad)
- **Spazio e schermature.**
- **Rivelatori di particelle.** Esempio: [Un semplice rivelatore di flusso](/home/examples/basic/simple_flux)
- **Ottica.** Esempio: [Luce Cherenkov](/home/examples/optical/cherenkov)
- **Campi magnetici.** Esempio: [Un semplice dipolo](/home/examples/fields/dipole)
- **Didattica.**

Vedi anche [Esempi](/home/examples)

<br/>

## Prova GEMC nel tuo browser

**Non è richiesta alcuna installazione.** Seleziona un badge per aprire un notebook Jupyter. Esegui la
simulazione, modifica la geometria o il fascio e osserva come cambiano i risultati.

{% assign visible_examples = site.data.examples | where: "display", true %}

<table class="zebra compact-table">
  <tbody>
    {% for example in visible_examples %}
    <tr>
      <td>
        <a href="{{ example.binder }}" target="_blank" rel="noopener noreferrer">
          <img src="{{ example.badge }}" alt="{{ example.title }}">
        </a>
      </td>
      <td>{{ example.task | default: example.header }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>


<br/>

## Esplora le simulazioni in 3D

Ruota ciascun modello per esaminarlo da diverse angolazioni. Seleziona il titolo per aprire l'esempio.
I modelli di CLAS12 mostrano i singoli rivelatori di un esperimento di fisica delle particelle in funzione.

{% assign gallery_examples = site.data.examples | where: "gallery", true %}

<div class="gallery-grid">
  {% for example in gallery_examples %}
    <article class="gallery-card">
      <h3 class="gallery-card-title">
        <a href="{{ example.link }}">
          {{ example.task | default: example.gallery_title | default: example.title }}
        </a>
      </h3>
      <iframe src="/home/assets/vtkjs-viewer.html?fileURL={{ example.vtksz }}"
        title="Interactive VTK.js view of {{ example.title }}"
        loading="lazy"></iframe>
      {% if example.header %}
        <p class="gallery-card-desc meta">{{ example.header }}</p>
      {% endif %}
    </article>
  {% endfor %}
</div>

<br/><br/>

## Scrivi il codice, visualizza la geometria, simulala con Geant4 e analizza i risultati

Il video seguente mostra il codice dell'esempio [Un semplice rivelatore di flusso](/home/examples/basic/simple_flux).
Quando si esegue il codice, `pyVista` visualizza subito la geometria. GEMC avvia quindi la simulazione
della geometria con Geant4. Gli hit vengono raccolti e analizzati.

Vedi anche la [guida rapida](/home/documentation/quickstart/) per configurare un bersaglio di metano gassoso
e contare le particelle che attraversano un rivelatore posto a valle del bersaglio.

{% include figure.html
src="/assets/images/gemc_showcase.gif"
alt="A proton beam hits a target, followed by a plot of deposited energy."
caption="
This example uses a liquid hydrogen target. Define the target and detector in Python with <code>pygemc</code>.
Preview the geometry, run the simulation, and plot the energy deposited in the detector."
%}

Questo estratto della configurazione mostra come posizionare un piano sottile a valle del bersaglio.
GEMC registra un hit di tipo %%flux%% ogni volta che una particella attraversa il piano.

```python
# Place a thin scoring plane downstream of the target.
flux_z = 50
flux_dx = 1
flux_dim = world_size * 0.8

# Define the plane as an air box inside the world volume.
gvolume = GVolume("FluxPlane")
gvolume.mother = "root"
gvolume.description = "Flux Scoring Plane"
gvolume.make_box(flux_dim * 0.5, flux_dim * 0.5, flux_dx * 0.5)
gvolume.material = "G4_AIR"
gvolume.set_position(0, 0, flux_z)

# Turn the volume into a GEMC flux detector and tag its output column.
gvolume.digitization = "flux"
gvolume.set_identifier("flux_plane", 1)
gvolume.publish(cfg)
```

<br/><br/>

## Il flusso di lavoro di GEMC

Descrivi il tuo esperimento una sola volta e modificalo quante volte vuoi senza dover ricompilare il codice.
GEMC memorizza la geometria e i materiali in un database ASCII o SQLite, separato dal motore di simulazione.
Puoi riutilizzare lo stesso modello con un fascio diverso oppure modificare un singolo componente
lasciando invariato il resto.

{% include figure.html
src="/assets/images/gemcArchitecture.svg"
alt="Database-driven architecture"
caption="
You describe your setup in Python (Step 1). GEMC builds the geometry, follows the particles, simulates the
detector response and writes the results (Steps 2–5).
"
%}

<br/>


GEMC salva i risultati in formato ASCII, CSV, JSON o ROOT. Usa `gemc-analyzer` per creare grafici a partire
dai dati contenuti nei file CSV o ROOT.

Per applicazioni avanzate, puoi estendere GEMC con plugin C++ per la risposta dei rivelatori,
l'emulazione dell'elettronica, i campi magnetici, le sorgenti di particelle e i formati di output.

<br/><br/>

## Varianti della geometria e run

Puoi identificare diverse versioni della stessa geometria di base mediante una stringa (%%variation%%)
o un numero intero (%%run%%). Puoi usare questi identificatori per eseguire GEMC con diverse configurazioni
o per registrare l'evoluzione della geometria nel tempo.
Ad esempio, in CLAS12 usavamo `rga_fall2018`, `rgm_summer2022` e così via per selezionare la configurazione
sperimentale. Il numero di %%run%% serviva a selezionare le costanti di calibrazione appropriate.

{% include figure.html
src="/assets/images/clas12v.gif"
alt="Two target positions inside the CLAS12 Central Detector"
caption="The target moves while the rest of the CLAS12 Central Detector stays in place."
%}

<br/><br/>

## Ultime notizie

<div class="news-feed news-feed--compact news-feed--homepage">
  {% assign shown_posts = 0 %}

{% for post in site.posts %}
{% assign show_post = false %}
{% if post.categories contains "news" %}
{% assign show_post = true %}
{% elsif post.categories contains "release" %}
{% assign show_post = true %}
{% elsif post.categories contains "roadmap" %}
{% assign show_post = true %}
{% endif %}

    {% if show_post %}
      {% include news-card.html post=post compact=true %}
      {% assign shown_posts = shown_posts | plus: 1 %}
    {% endif %}

    {% if shown_posts == 3 %}
      {% break %}
    {% endif %}

{% endfor %}
</div>

<p class="news-links">
  <a href="{{ "/news/" | relative_url }}">Tutte le notizie</a>
  ·
  <a href="{{ "/feed.xml" | relative_url }}">Feed RSS</a>
</p>

<br/><br/>

## Come citare GEMC

Se utilizzi GEMC, ricordati di citare il seguente articolo:

> M. Ungaro and the CLAS Collaboration, "The CLAS12 Geant4 simulation," *Nuclear Instruments and
> Methods in Physics Research Section A: Accelerators, Spectrometers, Detectors and Associated
> Equipment* **959**, 163422 (2020). <https://doi.org/10.1016/j.nima.2020.163422>

BibTeX:

```bibtex
@article{UNGARO2020163422,
  title = {The CLAS12 Geant4 simulation},
  journal = {Nuclear Instruments and Methods in Physics Research Section A: Accelerators,
             Spectrometers, Detectors and Associated Equipment},
  volume = {959},
  pages = {163422},
  year = {2020},
  issn = {0168-9002},
  doi = {https://doi.org/10.1016/j.nima.2020.163422},
  url = {https://www.sciencedirect.com/science/article/pii/S0168900220300279},
  author = {M. Ungaro and {CLAS Collaboration}},
  keywords = {Geant4, GEMC, Simulation, Software, Database, Monte Carlo, CAD, STL, GDML, MYSQL, C++}
}
```

Bibitem:

```latex
\bibitem{UNGARO2020163422}
M. Ungaro and the CLAS Collaboration,
\newblock The CLAS12 Geant4 simulation.
\newblock Nuclear Instruments and Methods in Physics Research Section A \textbf{959}, 163422 (2020).
\newblock \doi{10.1016/j.nima.2020.163422}
```

<br/><br/>

## Codice sorgente e licenza

Il [codice sorgente di GEMC](https://github.com/gemc/src) è distribuito ai sensi della
[licenza Apache, versione 2.0](/home/license/). Consulta [NOTICE](/home/license/#notice) per le attribuzioni
e i riconoscimenti a terzi. Il software dipende inoltre da componenti di terze parti con licenze proprie,
tra cui Geant4, CLHEP, Qt, ROOT, SQLite e Assimp.

<br/><br/>

<hr/>

## Una nota personale di Maurizio Ungaro

Durante la progettazione dei rivelatori di CLAS12, ho avuto il privilegio di lavorare con un gruppo
straordinario di fisici. Ciascuno di loro sapeva progettare strumenti complessi, realizzarne i prototipi,
costruirli, collaudarli e installarli. Ricordo le riunioni in cui si abbozzavano le idee su carta e come,
più tardi, potessi riconoscere e ammirare quei tratti di matita nel risultato finale.

Volevo che fossero loro a occuparsi direttamente delle simulazioni con Geant4, perché conoscevano in prima
persona la geometria e la risposta dei rivelatori. Volevo dar loro la possibilità di costruire un volume,
provare a spostarlo o cambiare materiale senza dover prima imparare a usare Geant4 o a programmare in C++.

È per questo che ho dato vita a GEMC. Spero che ti aiuti a sviluppare il tuo progetto e a trovare risposta
alle tue domande, qualunque sia il tuo campo.

Se usi GEMC nella ricerca o nella didattica, mi farebbe piacere sapere a cosa stai lavorando.
Se qualcosa non ti è chiaro o pensi che un esempio possa esserti utile, [scrivimi](mailto:{{ site.email }}).
Puoi anche [segnalare un problema](https://github.com/gemc/src/issues).
