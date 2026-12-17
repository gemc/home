---
layout: default
title: "Generator manipulations"
permalink: /examples/basic/generator_manipulations.html
lang: it
human_reviewed: false
---

# Manipolazioni del generatore
<hr style="height:4px;border:0;background:#4a90e2;">

Come si distribuiscono le particelle su un bersaglio o se ne variano le direzioni?

Usa GEMC 0.5 o versioni successive per questi esempi.
Consulta la [guida all'installazione]({{ site.baseurl }}/installation/) per l'eseguibile e l'ambiente Python.

Undici steering card indipendenti isolano lo smearing del vertice, gli angoli fissi e il campionamento angolare.
Ciascuna genera un geantino da 1 GeV all'interno dello stesso piccolo bersaglio tubolare per rappresentare un
evento sul bersaglio.
I grafici seguenti provengono da simulazioni nuove:
5.000 lanci per card, verificati rispetto ai record delle particelle generate prima di produrre i grafici. Ogni
caso include inoltre la propria vista GEMC di 100 eventi.

{% assign source = "https://github.com/gemc/src/tree/main/examples/basic/generator_manipulations" %}
{% assign source_files = source | replace: "/tree/", "/blob/" %}
{% assign cases = site.data.generator_cases %}

[Sfoglia l'esempio sorgente]({{ source }}), inclusa la geometria, le card YAML complete e i controlli automatici.

## Avvio rapido

Copia l'esempio dalla tua installazione di GEMC e genera la sua geometria ASCII:

```shell
gemc-example basic/generator_manipulations
cd generator_manipulations
python generator_manipulations.py -f ascii
gemc uniform_z.yaml -gui
```

Genera gli eventi con il controllo beam-on della GUI, quindi apri l'Analyzer. Le card di smearing XY
preparano un unico grafico 2D Y-rispetto-a-X. Lo smearing Z e gli angoli fissi preparano tre istogrammi; le
altre card preparano quattro grafici.
Tutte le card abilitano l'accumulo tra le chiamate beam-on. Qt Charts è richiesto per l'Analyzer della GUI.
Esegui una qualsiasi card senza %%-gui%% per produrre invece un campione CSV di 5.000 eventi con seed:

```shell
gemc uniform_z.yaml
```

Ogni card ha il proprio prefisso di output. Ad esempio, %%uniform_z%% produce i flussi CSV delle informazioni
generate e di quelle vere, usati per verificare che il bersaglio registri esattamente i vertici che sono stati
lanciati.

## Geometria e grandezze registrate

Il mondo in vuoto contiene un tubo di idrogeno liquido, centrato nell'origine, con raggio 25 mm e lunghezza
totale 40 mm, visualizzato al 20% di opacità per mantenere visibili le traiettorie al suo interno.
La sua sensibilità %%flux%% registra le particelle che vi hanno origine. Lo smearing rappresenta i vertici di
produzione degli eventi sul bersaglio.
I geantini non si diffondono né creano particelle secondarie; %%recordZeroEdep: true%% mantiene i loro hit sul
bersaglio.
Questo produce un hit per particella lanciata in queste configurazioni.

{% include figure.html
src="/assets/images/examples/generator_manipulations/gemc_view.png"
alt="Geantini originati in vertici con smearing all'interno del bersaglio cilindrico trasparente"
caption="Il bersaglio tubolare condiviso con 100 eventi della card uniform-Z, renderizzato da GEMC."
%}

{% assign vtk = "/assets/images/examples/generator_manipulations/generator_manipulations.vtksz" %}
<iframe
  src="{{ site.baseurl }}/assets/vtkjs-viewer.html?fileURL={{ site.baseurl }}{{ vtk }}"
  title="Vista interattiva del bersaglio tubolare"
  width="100%" height="420" loading="lazy"
  style="border:1px solid #d0d7de;">
</iframe>

I grafici dei vertici usano %%vx%%, %%vy%% e %%vz%% dalle informazioni vere del bersaglio, in mm. Questi sono i
vertici originali delle tracce. I campi %%avgx%%, %%avgy%% e %%avgz%% descrivono invece le posizioni
all'interno del bersaglio.
I grafici angolari usano le componenti della quantità di moto conservate %%px%%, %%py%% e %%pz%%, in MeV/c.

Le figure del sito web usano le funzioni di plotting dell'Analyzer di `pygemc` con le variabili e il layout
definiti nel blocco %%ganalysis%% di ciascuna card. Sono grafici offline degli stessi campi di dati mostrati
nella GUI. Le figure dello smearing Z del sito web pongono X e Y sopra un istogramma Z che si estende su
entrambe le colonne; la figura ad angolo fisso usa una riga di tre istogrammi. La GUI usa il proprio layout a
pannello singolo o a quattro slot.

## Casi dei vertici

Le card di smearing usano il centro spostato (2, -3, 0) mm per mostrare che gli offset casuali vengono aggiunti
alla posizione nominale. Lo smearing Z usa theta = 90 gradi; lo smearing XY e sferico usa theta = 45 gradi.
Tutte le card di smearing del vertice usano phi = 90 gradi.
XY uniforme e gaussiano variano entrambe le coordinate trasversali in modo indipendente e mostrano mappe 2D
Y-rispetto-a-X. Card separate uniform-Z e Gaussian-Z isolano la dispersione longitudinale.

- %%uniform%%: ciascun %%delta_vx%%, %%delta_vy%% o %%delta_vz%% non nullo è una semiampiezza attorno al
  proprio centro.
- %%gaussian%%: ciascun delta è una deviazione standard. Le finestre dei grafici unidimensionali mostrano
  cinque sigma; questi limiti di visualizzazione non troncano la generazione. Z gaussiano usa sigma = 3 mm,
  quindi la semilunghezza del bersaglio contiene più di sei sigma. Le code gaussiane sono illimitate; i
  campioni con seed vengono verificati per il contenimento.
- %%sphere%%: i punti sono uniformi in tutta una sfera di raggio
  %%sqrt(delta_vx^2 + delta_vy^2 + delta_vz^2)%%. Dispersioni (1, 2, 2) mm danno un raggio di 3 mm, anziché
  tre assi di un ellissoide. Le proiezioni sulle coordinate sono paraboliche e la CDF radiale è %%(r/R)^3%%.

{% assign vertex_cases = cases | where: "group", "Vertices" %}
{% for case in vertex_cases %}
### {{ case.title }}

{{ case.expected }}

[{{ case.name }}.yaml completa]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>Impostazioni delle particelle</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.view_events }} eventi per {{ case.title }}.{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## Casi angolari

Le card angolari fissano il vertice al centro del bersaglio, (0, 0, 0) mm. %%randomThetaModel%% supporta
%%uniform%%, %%gaussian%% e %%cosine%%.
Per %%uniform%%, %%delta_theta%% è una semiampiezza; per %%gaussian%%, è una deviazione standard.
Il modello %%cosine%% è uniforme in cos(theta) entro theta +/- delta_theta, dando una densità proporzionale a
sin(theta), ristretta a [0, 180] gradi.
Le card di smearing di theta usano %%delta_theta: 20*deg%% e theta nominale = 2 gradi. Il campionamento
uniforme copre [-18, 22] gradi; il campionamento gaussiano ha media 2 gradi e sigma 20 gradi. Un theta negativo
inverte la quantità di moto trasversale: l'angolo polare ricostruito è non negativo, con l'azimut spostato di
180 gradi.
Il campionamento cosine copre [0, 22] gradi perché le sue estrazioni sono ristrette agli angoli polari fisici.
Phi usa sempre il campionamento uniforme con semiampiezza %%delta_phi%%; non esiste alcun %%randomPhiModel%%.

Per la quantità di moto p, le componenti attese sono:

```text
px = p sin(theta) cos(phi)
py = p sin(theta) sin(phi)
pz = p cos(theta)
```

La card con theta e phi fissi imposta entrambi gli angoli rispettivamente a 3 e 45 gradi, e mostra solo i tre
istogrammi della quantità di moto. Theta uniforme, gaussiano e cosine mostrano %%px%% verticalmente rispetto a
%%pz%% orizzontalmente nei loro grafici 2D. Il caso cosine-theta produce inoltre una distribuzione %%pz%%
piatta. Theta fisso con una dispersione di phi traccia un arco nella proiezione %%px%%/%%py%%. Il caso di
avvolgimento attraversa i 360 gradi senza discontinuità nella quantità di moto.
Gli angoli del banco generato sono memorizzati in radianti; le steering card usano gradi espliciti.

{% assign angular_cases = cases | where: "group", "Angles" %}
{% for case in angular_cases %}
### {{ case.title }}

{{ case.expected }}

[{{ case.name }}.yaml completa]({{ source_files }}/{{ case.name }}.yaml)

<details markdown="1">
<summary>Impostazioni delle particelle</summary>

{% highlight yaml %}{{ case.particle }}{% endhighlight %}

</details>

{% capture event_caption %}GEMC: {{ case.view_events }} eventi per {{ case.title }}.{% endcapture %}
{% include figure.html src=case.event_image alt=case.title caption=event_caption link=case.event_image %}
{% include figure.html src=case.image alt=case.title caption=case.expected link=case.image %}
{% endfor %}

## Verifica e riproduzione

Da un albero sorgente GEMC configurato, esegui tutti gli 11 controlli:

```shell
meson test -C build --suite generator_manipulations --print-errorlogs
```

I controlli richiedono che ogni vertice sia all'interno del bersaglio e un hit sul bersaglio per ogni lancio.
Confrontano gli ID degli eventi e i vertici, confrontano le componenti della quantità di moto, ricostruiscono
theta e phi modulo 360 gradi e verificano le distribuzioni di probabilità attese.
I controlli XY verificano inoltre che i campioni trasversali siano non correlati. I test generano geometria e
output nuovi in directory temporanee, quindi ogni caso funziona anche isolatamente.

Per rigenerare le immagini di questa pagina e le impostazioni delle particelle dal repository del sito web:

```shell
python3 scripts/generate_example_assets.py generator_manipulations
```

La [guida agli asset]({{ site.baseurl }}/assets/assets.md) del sito web documenta gli ambienti locali
richiesti.
Vedi anche la [guida interna al generatore]({{ site.baseurl }}/documentation/generator/internal).

## Cose da provare

- Confronta le distribuzioni uniforme e gaussiana delle posizioni iniziali lungo l'asse del fascio.
- Mantieni fisso il punto iniziale e varia l'angolo di emissione. Confronta le tracce risultanti.
