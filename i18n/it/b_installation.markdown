---
layout: default
title: "Installazione"
permalink: /installation/

development_tag: dev
latest_tag: 0.5
latest_pytag: v0.5.0
latest_ctag: 0.3
dev_tag: dev
development_release_date: <small><time> → released nightly, shows commits</time></small>
latest_release_date: <small><time>→ released on 10/08/2026</time></small>
latest_prelease_date: <small><time>→ released on 10/08/2026</time></small>
latest_crelease_date: <small><time>→ released on 10/08/2026</time></small>
repo_link: https://github.com/gemc/src
prepo_link: https://github.com/gemc/src
release_notes: https://github.com/gemc/src/releases
prelease_notes: https://github.com/gemc/pygemc/releases
crelease_notes: https://github.com/gemc/clas12-systems/releases
binary_tag: dev
binary_geant4_tag: 11.5.0
path_prefix: /path/to/gemc
docker_local_mount: ~/mywork
docker_remote_mount: /mywork
lang: it
human_reviewed: false
---

<!-- Upcoming with the next release -->

## Primi passi con GEMC

Se sei alle prime armi con GEMC, [prova un notebook nel browser](/home/#try-gemc-in-your-browser).
Puoi modificare la configurazione ed eseguire una simulazione senza installare nulla.

Per lavorare in locale, `gemc` esegue la simulazione e `pygemc` ti aiuta a progettare la geometria e ad
analizzare i risultati. La maggior parte degli esempi usa entrambi. Se scarichi una distribuzione binaria,
installa il pacchetto Python separatamente.

| Scopo                                        | Da dove iniziare                                                          |
|----------------------------------------------|---------------------------------------------------------------------------|
| Eseguire una simulazione sul mio computer     | [Scarica GEMC](#download-a-precompiled-binary-distribution)                |
| Progettare la geometria o analizzare i dati   | [Installa pygemc](#install-the-python-api)                                 |
| Eseguire un notebook in locale                | [JupyterLab](#run-the-tutorials-in-jupyterlab)                             |
| Usare un container                           | [Docker](#run-in-a-docker-container) o [Apptainer](#run-using-apptainer)   |
| Contribuire allo sviluppo di GEMC             | [Compila dai sorgenti](#build-from-source)                                 |


Una volta installati entrambi i componenti, [esegui la tua prima simulazione](/home/documentation/quickstart/).

<br/>

## Indice

- [Installare l'API Python](#install-the-python-api)
- [Scaricare una distribuzione binaria precompilata](#download-a-precompiled-binary-distribution)
- [Compilare dai sorgenti](#build-from-source)
- [Eseguire i tutorial in JupyterLab](#run-the-tutorials-in-jupyterlab)
- [Eseguire GEMC in un container Docker](#run-in-a-docker-container)
- [Eseguire GEMC con Apptainer](#run-using-apptainer)
- [Note di rilascio](#release-notes) e [licenza](#license)
- *Appendice*:
  - [Prerequisiti software per l'installazione dei binari](#software-prerequisites-for-binary-installation)
  - [Prerequisiti software e installazione di Geant4 per la compilazione di
    GEMC](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
  - [Piattaforme supportate e testate](#supported-and-tested-platforms)

<br/><br/>

## Installare l'API Python

<br/>

`pygemc` è disponibile su [PyPI](https://pypi.org/project/pygemc/).
Per le installazioni dirette con `pip`, usa Python 3.10-3.14 in un ambiente virtuale. Su macOS, usa
`brew install python@3.14` e, quando crei l'ambiente, scegli `python3.14` anziché il comando generico `python3`.

Crea e attiva l'ambiente:

```shell
python3 -m venv ~/venv/pygemc
source ~/venv/pygemc/bin/activate
python -m pip install pygemc
```

### Installare PyVista

Il pacchetto Python include `pyvista` per esaminare la geometria. Per esportare in formato VTK in Jupyter,
aggiungi allo stesso ambiente gli strumenti opzionali per i notebook.

```shell
python -m pip install "pygemc[jupyter]"
```

Puoi installare le dipendenze opzionali per l'analisi dei file ROOT con:

```shell
python -m pip install "pygemc[root]"
```

### Versioni di Python e strumenti per le mesh

Con la prossima release, pygemc supporterà Python 3.10-3.15 (`>=3.10,<3.16`). Il relativo sottoprogetto Meson
gestirà entrambi gli ambienti Python, quello di GEMC e quello dei sistemi CLAS12, selezionerà un interprete
supportato tra quelli installati e installerà le dipendenze principali durante `meson install`. Per riparare
le mesh e generare anteprime affidabili delle operazioni booleane è necessario il gruppo di dipendenze
opzionali `mesh` (`python -m pip install "pygemc[mesh]"`). Se pymeshlab non è disponibile per la tua versione
di Python o per la tua piattaforma, usa un interprete Python compatibile per installare queste dipendenze.
In assenza di pymeshlab, la generazione delle anteprime delle operazioni booleane produce un avviso e ricorre
a VTK, una soluzione alternativa meno affidabile.

<br/>

## Scaricare una distribuzione binaria precompilata

Gli archivi tar della distribuzione binaria contengono l'eseguibile `gemc` e gli esempi (ma non `pygemc`).
Le versioni per Linux sono disponibili per `amd64` e `arm64`. La versione per macOS è nativa per Apple Silicon
(`arm64`).

Verifica i [prerequisiti software per l'installazione dei binari](#software-prerequisites-for-binary-installation)
prima di estrarre il contenuto dell'archivio tar.

Per prima cosa, scegli una directory di installazione:

```shell
gemc_home=/path/to/gemc
mkdir -p "$gemc_home"
cd "$gemc_home"
```

Poi usa i comandi della scheda corrispondente alla tua distribuzione Linux e all'architettura della CPU.
Questi comandi installano GEMC e i file Geant4 data.

{% capture tab1 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-fedora-44-amd64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab2 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-fedora-44-arm64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab3 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-almalinux-10-amd64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab4 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-almalinux-10-arm64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab5 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-ubuntu-24.04-amd64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab6 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-ubuntu-24.04-arm64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab7 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-ubuntu-26.04-amd64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab8 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-ubuntu-26.04-arm64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab9 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-debian-13-amd64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab10 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-debian-13-arm64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab11 %}

```shell
archive=gemc-dev-geant4-{{ page.binary_geant4_tag }}-archlinux-latest-amd64.tar.gz
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
./install_geant4_data.sh
```

{% endcapture %}

{% capture tab12 %}

Il nome dell'archivio per macOS include le versioni di macOS e Clang del sistema su cui è stato compilato
GEMC e può quindi variare nel tempo. Ricava il nome esatto dalla release `{{ page.binary_tag }}`, poi scarica
l'archivio ed estrai il contenuto:

```shell
archive=$(curl -sL https://api.github.com/repos/gemc/src/releases/tags/{{ page.binary_tag }} \
  | grep -oE 'gemc-{{ page.binary_tag }}-geant4-{{ page.binary_geant4_tag }}-macosx[0-9]+-clang[0-9]+-arm64\.tar\.gz' \
  | head -1)
curl -L -o "$archive" "{{ page.release_notes }}/download/{{ page.binary_tag }}/$archive"
tar -xzf "$archive" -C "$gemc_home" --strip-components=1
xattr -dr com.apple.quarantine "$gemc_home"   # clear Gatekeeper quarantine on the downloaded binaries
./install_geant4_data.sh
```

{% endcapture %}

{% include tabs.html
id="install_binary_tarball"
count=12
tab1_title="Fedora 44 amd64"
tab1_content=tab1

tab2_title="Fedora 44 arm64"
tab2_content=tab2

tab3_title="AlmaLinux 10 amd64"
tab3_content=tab3

tab4_title="AlmaLinux 10 arm64"
tab4_content=tab4

tab5_title="Ubuntu 24.04 amd64"
tab5_content=tab5

tab6_title="Ubuntu 24.04 arm64"
tab6_content=tab6

tab7_title="Ubuntu 26.04 amd64"
tab7_content=tab7

tab8_title="Ubuntu 26.04 arm64"
tab8_content=tab8

tab9_title="Debian 13 amd64"
tab9_content=tab9

tab10_title="Debian 13 arm64"
tab10_content=tab10

tab11_title="Arch Linux amd64"
tab11_content=tab11

tab12_title="macOS arm64 (Apple Silicon)"
tab12_content=tab12
%}

<br/>
Dopo l'installazione, carica il file di configurazione dell'ambiente GEMC nella shell corrente. Aggiungi
questa riga a `.bashrc` o `.zshrc` se vuoi che l'ambiente sia disponibile in ogni shell:

```shell
source /path/to/gemc/gemc.env
```

Esegui alcuni controlli per verificare l'installazione:

```shell
gemc -v
test_gdynamic_plugin_load
test_gdata_event_verbose
```


<br/>



## Compilare dai sorgenti

Per compilare GEMC è necessario Geant4. Per l'elenco completo dei requisiti, consulta la sezione
[Prerequisiti software e installazione di Geant4 per la compilazione di
GEMC](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
nell'appendice.

<br/>

### 1. Ottenere i sorgenti

Scarica il codice:

{% capture tab1 %}
Scarica l'ultima release:

```shell
git clone -c advice.detachedHead=false --branch {{ page.latest_tag }} {{ page.repo_link }}
cd src
```

{% endcapture %}

{% capture tab2 %}
Clona il repository per compilare la versione di sviluppo aggiornata ogni notte:

```shell
git clone --depth=1 {{ page.repo_link }}
cd src
```

{% endcapture %}

{% include tabs.html
id="clone-gemc-commands"

count=2
tab1_title="Release"
tab1_content=tab1
tab2_title="GitHub Repository" 
tab2_content=tab2

%}






<br/>

### 2. Configurare la compilazione e installare GEMC

Per compilare e installare GEMC si usa il sistema di build [Meson](https://mesonbuild.com).

La fase di **configurazione** verifica la presenza delle dipendenze necessarie e scarica le librerie esterne.
In questo esempio usiamo la directory `build`.

```shell
meson setup build --prefix=/path/to/install/gemc
```

La fase di **installazione** compila e installa GEMC. Qui usiamo `-q` per ridurre i messaggi di compilazione.

```shell
meson install -C build -q
```

Dopo l'installazione, puoi eseguire `meson test -C build` per verificare la build di GEMC appena configurata.

<br/>

### Opzioni di compilazione

- L'opzione di configurazione `-Droot=enabled` aggiunge il supporto per ROOT (ROOT deve essere già installato).
- L'opzione di configurazione `-Di_test=true` abilita le interfacce grafiche nei test.
- Usa `-v` durante la compilazione o i test per ottenere un output dettagliato.
- Per eliminare la directory di build e ricominciare da capo, usa `rm -rf build` e ripeti la configurazione.
- Usa `-jN` per impostare il numero di thread da utilizzare durante la compilazione.

<br/>

### Dopo l'installazione

Aggiungi queste righe al file di configurazione della shell (ad esempio `~/.bashrc` o `~/.zshrc`):

```shell
export PATH=/path/to/install/gemc/bin:/path/to/install/gemc/python_env/bin:$PATH
```

La seconda voce di PATH aggiunge l'ambiente virtuale Python fornito con GEMC, in modo che `python3`
faccia riferimento all'interprete dell'ambiente virtuale. In questo modo puoi usare `import pygemc`
nei tuoi script.

Verifica il simulatore e gli strumenti Python installati con:

```shell
gemc -v
gemc-system-template --help
gemc-analyzer --help
```


<br/>

### Compilare dai sorgenti i sistemi di rivelatori di CLAS12

I sistemi di rivelatori di CLAS12
([`clas12-systems`](https://github.com/gemc/clas12-systems)), a partire dalla versione 0.3, si compilano con
la stessa procedura Meson e non richiedono più che GEMC sia già installato. In un ambiente con il solo Geant4,
ad esempio un'immagine Docker di [`g4install`](https://github.com/gemc/g4install), il sistema di build compila
automaticamente GEMC dal sottoprogetto `gemc` e lo installa con lo stesso prefisso di installazione. È quindi
possibile installare da zero la geometria dei rivelatori e i plugin. Solo Geant4 deve essere già presente
(non viene mai compilato). Per individuare GEMC, il sistema di build dà la precedenza al percorso specificato
esplicitamente con `-Duse-gemc-location=<dir>`, poi cerca un'installazione esistente tramite `PATH` o
pkg-config e infine ricorre alla compilazione del sottoprogetto dai sorgenti.

```shell
git clone --depth=1 --branch {{ page.latest_ctag }} https://github.com/gemc/clas12-systems
cd clas12-systems
meson setup build --prefix="$PWD/install"   # builds GEMC too if none is installed
meson compile -C build
meson install -C build
```

Con la prossima release, quando si compila CLAS12 utilizzando un'installazione esistente di GEMC, il sistema
di build installerà o aggiornerà anche `pygemc` e i relativi strumenti da riga di comando in `python_env`,
seguendo la stessa struttura di directory dell'installazione autonoma di GEMC.


<br/><br/>

## Eseguire i tutorial in JupyterLab

<!-- Upcoming with the next release -->

Per eseguire i [tutorial di GEMC](/home/#try-gemc-in-your-browser) in locale o su un cluster, scegli Docker o
Apptainer. Entrambi usano la stessa immagine precompilata.

```shell
# Docker
docker run --rm -p 8888:8888 ghcr.io/gemc/binder-tutorials:latest

# Apptainer
apptainer pull gemc-binder-tutorials.sif docker://ghcr.io/gemc/binder-tutorials:latest
apptainer exec gemc-binder-tutorials.sif jupyter lab --ip=0.0.0.0 --no-browser
```

<br/>

## Eseguire GEMC in un container Docker

Puoi usare Docker per eseguire GEMC. Le immagini disponibili sono elencate di seguito.
Sono supportate entrambe le architetture `arm64` e `amd64` (tranne per le immagini di Arch Linux, disponibili
solo per `amd64` [^1]).

{:.zebra}

| Sistema operativo | Versione di GEMC | Indirizzo del registro | arm64 | amd64 |
|-------------------|------------------|------------------------|-------|-------|
{% for img in site.data.docker.images -%}
| {{ img.id }} {{ img.osversion }} | {{ img.gemcv }} | ```{{ img.tag }}``` | {{ img.arm64 }} | {{ img.amd64 }} |
{% endfor %}

Gli indirizzi riportati sopra fanno riferimento alle immagini di [Docker Hub](https://hub.docker.com/r/gemc/gemc),
pubblicate nell'ambito del programma
[Docker-Sponsored Open Source](https://www.docker.com/community/open-source/application/), che consente di
scaricare immagini in forma anonima senza limiti. Le immagini sono copie delle build di riferimento pubblicate
su [GitHub Container Registry](https://github.com/gemc/src/pkgs/container/src). I due registri hanno contenuti
e tag identici. Per scaricare le immagini da GHCR, sostituisci il prefisso `docker.io/gemc/gemc:` con
`ghcr.io/gemc/src:` mantenendo lo stesso tag, ad esempio `ghcr.io/gemc/src:dev-ubuntu-24.04`.

Per salvare e conservare il tuo lavoro, ti consigliamo di montare una directory locale nel container.
A titolo di esempio, i comandi seguenti associano il percorso del container `{{ page.docker_remote_mount }}` a
`{{ page.docker_local_mount }}` e usano l'immagine `{{ site.data.docker.images[0].tag }}`.

[^1]: Sui Mac con Apple Silicon, aggiungi l'opzione `--platform linux/amd64` al comando `docker run` se vuoi
usare le immagini `archlinux amd64`.

<br/>

### Modalità batch

```
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} {{ site.data.docker.images[0].tag }} bash
```

<br/>

### Interfaccia grafica nel browser

Per semplificare la sessione interattiva, imposta queste variabili. Scegli una password personale:

```shell
VPORTS=(-p 6080:6080 -p 5900:5900)
VNC_PASS=(-e X11VNC_PASSWORD=change-me)
VNC_BIND=(-e VNC_BIND=0.0.0.0)
GEO_FLAGS=(-e GEOMETRY=1920x1200)
```

```shell
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} $VPORTS $VNC_BIND $VNC_PASS $GEO_FLAGS {{ site.data.docker.images[0].tag }}
```

Poi apri [`http://localhost:6080/vnc.html`](http://localhost:6080/vnc.html) nel browser per accedere
all'interfaccia grafica.

<br/>



## Eseguire GEMC con Apptainer

Sui sistemi Linux puoi usare `apptainer` (in precedenza `singularity`) per eseguire container Docker.
Puoi usarlo con le immagini Docker elencate sopra. Funziona in modo simile a Docker, ma devi caricare
esplicitamente lo script di avvio nella shell corrente con il comando source.

```
apptainer exec --cleanenv --bind {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} docker://{{ site.data.docker.images[0].tag }} bash
```

Poi esegui:

```
source /usr/local/bin/docker-entrypoint.sh
gemc -v
```

<br/>

> [!WARNING]
> L'interfaccia grafica, in particolare le finestre OpenGL, potrebbe non funzionare correttamente in Apptainer
> quando ti connetti tramite un host remoto.


<br/>

<blockquote class="doc-important" markdown="1">
**Nota**

Apptainer usa una directory di cache predefinita per memorizzare le immagini. Se si riempie, scegli un percorso
con spazio su disco sufficiente per la directory della cache e quella dei file temporanei.
Ad esempio, imposta `sim_cache` su un percorso con spazio sufficiente:

```shell
	export sif_cache=/path/to/$USER/cache
```

poi imposta queste variabili:

```shell
	export APPTAINER_CACHEDIR=$sif_cache/apptainer-cache
	export APPTAINER_TMPDIR=$sif_cache/apptainer-tmp
	export TMPDIR=$sif_cache/apptainer-tmp
```

ed esegui di nuovo apptainer.
</blockquote>


<br/><br/>

### Note di rilascio

- `gemc` [{{ page.latest_tag }}][gemc-release] {{ page.latest_release_date }}{: .meta }
- `pygemc` [{{ page.latest_pytag }}][pygemc-release] {{ page.latest_prelease_date }}{: .meta }
- `clas12-systems` [{{ page.latest_ctag }}][clas12-release] {{ page.latest_crelease_date }}{: .meta }
- [`dev`]({{ page.release_notes }}/tag/{{ page.development_tag }}) {{ page.development_release_date }}{: .meta }


<br/><br/><br/>

# Appendice

### Licenza

Consulta le [condizioni di licenza](/home/license/).

<br/>


[gemc-release]: {{ page.release_notes }}/tag/{{ page.latest_tag }}
[pygemc-release]: {{ page.prelease_notes }}/tag/{{ page.latest_pytag }}
[clas12-release]: {{ page.crelease_notes }}/tag/{{ page.latest_ctag }}

<br/>

### Requisiti per funzionalità specifiche

La [lettura in streaming](/home/documentation/sro/plugins/) richiede le interfacce SRO di GEMC 0.5 e i plugin
degli esperimenti ricompilati utilizzando la stessa installazione di GEMC. Il codificatore JLAB di FT-Cal
fa parte di `clas12-systems`. La sola installazione di `pygemc` non fornisce l'implementazione nativa di SRO.

Gli [esempi sul vertice e sulle distribuzioni angolari](/home/examples/basic/generator_manipulations)
includono 11 file di configurazione delle simulazioni (steering card) e grafici dell'Analyzer già pronti.
Usa GEMC 0.5 o una versione successiva. I grafici dell'interfaccia grafica richiedono Qt Charts.
Le simulazioni in modalità batch e i controlli sui file CSV di questi esempi funzionano anche senza Qt Charts.

Con la prossima release, gli strumenti di Qt Linguist compileranno i cataloghi delle traduzioni dell'interfaccia
grafica durante la compilazione di GEMC. Le traduzioni di Qt consentiranno di localizzare le finestre di dialogo
standard. I comandi di installazione dei pacchetti riportati di seguito includono entrambi i componenti.
Anche la versione di Qt distribuita da Homebrew fornisce questi strumenti e cataloghi. La lingua dell'interfaccia
grafica verrà rilevata automaticamente, con la possibilità di specificarla tramite `-language=<code>`.


<br/>

## Prerequisiti software per l'installazione dei binari

<br/>

Per l'installazione da un archivio tar della distribuzione binaria sono necessari solo i pacchetti richiesti
per l'esecuzione di `gemc` e gli strumenti per scaricare ed estrarre l'archivio. ROOT è stato escluso
intenzionalmente da questo elenco.

<br/>

{% capture btab1 %}

```shell
dnf install -y --allowerasing ca-certificates curl gzip tar expat sqlite-libs zlib \
libX11 libXext libXmu libXt mesa-libEGL mesa-libGL qt6-qtbase qt6-qtsvg qt6-qtcharts qt6-qttranslations tbb
```

{% endcapture %}

{% capture btab2 %}

```shell
dnf install -y --allowerasing ca-certificates curl gzip tar expat sqlite-libs zlib \
libX11 libXext libXmu libXt mesa-libEGL mesa-libGL qt6-qtbase qt6-qtsvg qt6-qtcharts qt6-qttranslations tbb
```

{% endcapture %}

{% capture btab3 %}

```shell
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata \
ca-certificates curl gzip tar libexpat1 libsqlite3-0 zlib1g \
libegl1 libgl1 libx11-6 libxext6 libxmu6 libxt6 \
libqt6core6t64 libqt6gui6 libqt6widgets6 libqt6opengl6 libqt6openglwidgets6 \
libqt6svg6 libqt6charts6 qt6-translations-l10n libtbb12
```

{% endcapture %}

{% capture btab4 %}

```shell
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata \
ca-certificates curl gzip tar libexpat1 libsqlite3-0 zlib1g \
libegl1 libgl1 libx11-6 libxext6 libxmu6 libxt6 \
libqt6core6t64 libqt6gui6 libqt6widgets6 libqt6opengl6 libqt6openglwidgets6 \
libqt6svg6 libqt6charts6 qt6-translations-l10n libtbb12
```

{% endcapture %}

{% capture btab5 %}

```shell
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata \
ca-certificates curl gzip tar libexpat1 libsqlite3-0 zlib1g \
libegl1 libgl1 libx11-6 libxext6 libxmu6 libxt6 \
libqt6core6t64 libqt6gui6 libqt6widgets6 libqt6opengl6 libqt6openglwidgets6 \
libqt6svg6 libqt6charts6 qt6-translations-l10n libtbb12
```

{% endcapture %}

{% capture btab6 %}

```shell
pacman-key --init && pacman-key --populate
pacman -Sy --noconfirm archlinux-keyring
pacman -Syu --noconfirm --needed ca-certificates curl gzip tar expat sqlite zlib \
libx11 libxext libxmu libxt mesa qt6-base qt6-svg qt6-charts qt6-translations tbb
```

{% endcapture %}

{% capture btab7 %}

L'eseguibile è collegato alle librerie Qt, SQLite, expat, zlib e TBB fornite da Homebrew. XQuartz fornisce
l'ambiente di esecuzione X11/OpenGL utilizzato per la visualizzazione.

```shell
brew install qt sqlite expat zlib tbb
brew install --cask xquartz
```

{% endcapture %}

{% include tabs.html
id="binary_install_requirements"
count=7
tab1_title="Fedora 44"
tab1_content=btab1

tab2_title="AlmaLinux 10"
tab2_content=btab2

tab3_title="Ubuntu 24.04"
tab3_content=btab3

tab4_title="Ubuntu 26.04"
tab4_content=btab4

tab5_title="Debian 13"
tab5_content=btab5

tab6_title="Arch Linux"
tab6_content=btab6

tab7_title="macOS"
tab7_content=btab7
%}

<br/>

## Prerequisiti software e installazione di Geant4 per la compilazione di GEMC

<br/>

- Strumenti di build e compilatori:

    - Compilatore C++ e libreria standard con supporto per C++20 per GEMC 0.5 o versioni successive — GCC 11+,
      Clang 13+ o Apple Clang 14+. Tutte le piattaforme supportate includono già un compilatore adeguato
    - [CMake](https://cmake.org) 3.16 o versione successiva
    - [Meson](https://mesonbuild.com) 1.10.1 o versione successiva

<br/>

- Pacchetti di sistema (generalmente installati tramite il gestore di pacchetti del sistema):

    - expat: 2.0.1 o superiore
    - zlib: 1.2.3 o superiore
    - [Qt6](https://www.qt.io): 6.4.2 o superiore (necessario per l'interfaccia grafica). SVG fornisce le icone
      della barra degli strumenti e Charts abilita l'Analyzer nell'interfaccia grafica. Entrambi i moduli sono
      opzionali
    - [ROOT](https://root.cern): 6.36.04 o superiore (opzionale, necessario per l'output in formato ROOT)

<br/>

Comandi su una sola riga per installare i pacchetti di base e le dipendenze su macOS e su alcune delle
distribuzioni Linux più diffuse:

<br/>

{% capture tab1 %}

```shell
dnf install -y --allowerasing git make cmake gcc-c++ gdb valgrind libxcrypt-devel \
expat-devel zlib zlib-devel mariadb-devel sqlite-devel python3-devel ninja-build \
mesa-libGL-devel mesa-libGLU-devel libX11-devel libXpm-devel libXft-devel \
libXt-devel libXmu-devel libXrender-devel xorg-x11-server-Xvfb xrandr \
bzip2 wget curl nano bash zsh hostname gedit environment-modules pv which \
psmisc procps mailcap net-tools rsync patch bash-completion python3-numpy \
xterm x11vnc openbox lxqt-panel dejavu-sans-mono-fonts \
qt6-qtbase-devel qt6-qtsvg qt6-qtsvg-devel qt6-qtcharts-devel \
qt6-qttools-devel qt6-qttranslations \
root liblsan libasan libubsan libtsan tbb
```

{% endcapture %}

{% capture tab2 %}

```shell
dnf install -y --allowerasing git make cmake gcc-c++ gdb valgrind libxcrypt-devel \
expat-devel zlib zlib-devel mariadb-devel sqlite-devel python3-devel ninja-build \
mesa-libGL-devel mesa-libGLU-devel libX11-devel libXpm-devel libXft-devel \
libXt-devel libXmu-devel libXrender-devel \
bzip2 wget curl nano bash zsh hostname gedit environment-modules pv which \
psmisc procps mailcap net-tools rsync patch bash-completion python3-numpy \
xterm dejavu-sans-mono-fonts \
qt6-qtbase-devel qt6-qtsvg qt6-qtsvg-devel qt6-qtcharts-devel \
qt6-qttools-devel qt6-qttranslations \
root liblsan libasan libubsan libtsan tbb
```

{% endcapture %}

{% capture tab3 %}

```shell
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata \
git make cmake g++ gdb valgrind libcrypt-dev libexpat1-dev zlib1g zlib1g-dev \
libmysqlclient-dev libsqlite3-dev python3-dev python3-venv ninja-build \
libgl1-mesa-dev libglu1-mesa-dev libx11-dev libxpm-dev libxft-dev \
libxt-dev libxmu-dev libxrender-dev xvfb x11-xserver-utils \
bzip2 wget curl nano bash zsh hostname gedit environment-modules pv which \
ca-certificates psmisc procps mailcap net-tools rsync patch bash-completion python3-numpy \
xterm x11vnc openbox tint2 dbus-x11 fonts-dejavu-core \
qt6-base-dev libqt6opengl6 libqt6openglwidgets6 qt6-base-dev-tools libqt6svg6 qt6-svg-dev \
qt6-charts-dev qt6-l10n-tools qt6-translations-l10n \
liblz4-dev liblzma-dev libzstd-dev \
liblsan0 libasan8 libubsan1 libtsan2 libtbb12
```

{% endcapture %}

{% capture tab4 %}

```shell
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata \
git make cmake g++ gdb valgrind libcrypt-dev libexpat1-dev zlib1g zlib1g-dev \
libmysqlclient-dev libsqlite3-dev python3-dev python3-venv ninja-build \
libgl1-mesa-dev libglu1-mesa-dev libx11-dev libxpm-dev libxft-dev \
libxt-dev libxmu-dev libxrender-dev xvfb x11-xserver-utils \
bzip2 wget curl nano bash zsh hostname gedit environment-modules pv which \
ca-certificates psmisc procps mailcap net-tools rsync patch bash-completion python3-numpy \
xterm x11vnc openbox tint2 dbus-x11 fonts-dejavu-core \
qt6-base-dev libqt6opengl6 libqt6openglwidgets6 qt6-base-dev-tools libqt6svg6 qt6-svg-dev \
qt6-charts-dev qt6-l10n-tools qt6-translations-l10n \
liblz4-dev liblzma-dev libzstd-dev \
liblsan0 libasan8 libubsan1 libtsan2 libtbb12
```

{% endcapture %}

{% capture tab5 %}

```shell
DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata \
git make cmake g++ gdb valgrind libcrypt-dev libexpat1-dev zlib1g zlib1g-dev \
libmariadb-dev libsqlite3-dev python3-dev python3-venv ninja-build \
libgl1-mesa-dev libglu1-mesa-dev libx11-dev libxpm-dev libxft-dev \
libxt-dev libxmu-dev libxrender-dev xvfb x11-xserver-utils \
bzip2 wget curl nano bash zsh hostname gedit environment-modules pv which \
ca-certificates psmisc procps mailcap net-tools rsync patch bash-completion python3-numpy \
xterm x11vnc openbox tint2 dbus-x11 fonts-dejavu-core \
qt6-base-dev libqt6opengl6-dev libqt6openglwidgets6 qt6-base-dev-tools libqt6svg6 qt6-svg-dev \
qt6-charts-dev qt6-l10n-tools qt6-translations-l10n \
liblz4-dev liblzma-dev libzstd-dev \
liblsan0 libasan8 libubsan1 libtsan2 libtbb12
```

{% endcapture %}

{% capture tab6 %}

```shell
pacman-key --init && pacman-key --populate
pacman -Sy --noconfirm archlinux-keyring
pacman -Syu --noconfirm --needed git make cmake gcc gdb valgrind expat zlib \
mariadb mariadb-libs sqlite python python-pip ninja mesa glu \
libx11 libxpm libxft libxt libxmu libxrender xorg-server-xvfb xorg-xrandr \
bzip2 wget curl nano bash zsh inetutils gedit pv which fakeroot \
psmisc procps mailcap net-tools rsync patch bash-completion ncurses python-numpy \
xterm tigervnc openbox ttf-dejavu qt6-base qt6-svg qt6-charts qt6-tools qt6-translations root gcc-libs tbb
```

{% endcapture %}

{% capture tab7 %}

```shell
brew install gnu-tar cmake mysql qt freeglut modules sqlite meson
```

{% endcapture %}

{% include tabs.html
id="install_requirements"
count=7
tab1_title="Fedora 44"
tab1_content=tab1

tab2_title="AlmaLinux 10"
tab2_content=tab2

tab3_title="Ubuntu 24.04"
tab3_content=tab3

tab4_title="Ubuntu 26.04"
tab4_content=tab4

tab5_title="Debian 13"
tab5_content=tab5

tab6_title="Arch Linux"
tab6_content=tab6

tab7_title="MacOS"
tab7_content=tab7
%}

<br/>

- Librerie esterne, compilate dai sorgenti con lo stesso standard C++ usato per GEMC (C++20 per GEMC 0.5 o
  versioni successive):

    - [CLHEP](https://proj-clhep.web.cern.ch/proj-clhep/): 2.4.6.0 o superiore
    - [Xerces-C](https://xerces.apache.org/xerces-c/): 3.2 o superiore
    - [Geant4](https://geant4.web.cern.ch): 11.3.2 o superiore

<br/>

> [!IMPORTANT]
> GEMC può usare qualsiasi installazione personalizzata di `CLHEP`/`Xerces-C`/`Geant4`. Tuttavia,
> **consigliamo di usare il repository [g4install](https://github.com/gemc/g4install) per installare Geant4**,
> poiché consente la coesistenza di più versioni di Geant4 e fornisce gli script di installazione.

<br/>

## Piattaforme supportate e testate

- macOS: 26 (Apple Silicon, `arm64`)
  {% for img in site.data.docker.images -%}
  {% if img.gemcv == "dev" %}
- {{ img.id }}: {{ img.osversion }}
  {% endif %}>
  {% endfor %}

<br/>
<br/>
<br/>
