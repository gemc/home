---
layout: default
title: "Installation"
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
lang: fr
human_reviewed: false
---

<!-- Upcoming with the next release -->

## Premiers pas avec GEMC

Si vous débutez avec GEMC, [essayez un notebook dans votre navigateur](/home/#try-gemc-in-your-browser).
Vous pouvez modifier la configuration et lancer une simulation sans rien installer.

Pour travailler en local, `gemc` exécute la simulation et `pygemc` vous aide à concevoir la géométrie et à
analyser les résultats. La plupart des exemples utilisent les deux. Si vous téléchargez une distribution
binaire, installez le paquet Python séparément.

| Objectif                          | Par où commencer                                                          |
|-----------------------------------|---------------------------------------------------------------------------|
| Lancer une simulation sur mon ordinateur | [Télécharger GEMC](#download-a-precompiled-binary-distribution)    |
| Concevoir une géométrie ou analyser des données | [Installer pygemc](#install-the-python-api)                 |
| Exécuter un notebook en local     | [JupyterLab](#run-the-tutorials-in-jupyterlab)                            |
| Utiliser un conteneur             | [Docker](#run-in-a-docker-container) ou [Apptainer](#run-using-apptainer) |
| Travailler sur GEMC lui-même      | [Compiler à partir des sources](#build-from-source)                       |


Une fois les deux composants installés, [lancez votre première simulation](/home/documentation/quickstart/).

<br/>

## Table des matières

- [Installer l'API Python](#install-the-python-api)
- [Télécharger une distribution binaire précompilée](#download-a-precompiled-binary-distribution)
- [Compiler à partir des sources](#build-from-source)
- [Exécuter les tutoriels dans JupyterLab](#run-the-tutorials-in-jupyterlab)
- [Exécuter GEMC dans un conteneur Docker](#run-in-a-docker-container)
- [Exécuter GEMC avec Apptainer](#run-using-apptainer)
- [Notes de version](#release-notes) et [licence](#license)
- *Annexe* :
  - [Prérequis logiciels pour l'installation binaire](#software-prerequisites-for-binary-installation)
  - [Prérequis logiciels et installation de Geant4 pour la compilation de
    GEMC](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
  - [Plateformes prises en charge et testées](#supported-and-tested-platforms)

<br/><br/>

## Installer l'API Python

<br/>

`pygemc` est disponible sur [PyPI](https://pypi.org/project/pygemc/).
Pour une installation directe avec `pip`, utilisez Python 3.10 à 3.14 dans un environnement virtuel. Sur macOS,
exécutez `brew install python@3.14` et utilisez `python3.14` plutôt que la commande `python3` sans numéro de
version lors de la création de l'environnement.

Créez et activez l'environnement :

```shell
python3 -m venv ~/venv/pygemc
source ~/venv/pygemc/bin/activate
python -m pip install pygemc
```

### Installer PyVista

Le paquet Python inclut `pyvista` pour inspecter la géométrie. Pour exporter au format VTK dans Jupyter,
ajoutez les outils facultatifs pour les notebooks au même environnement.

```shell
python -m pip install "pygemc[jupyter]"
```

Pour installer les dépendances facultatives nécessaires à l'analyse des fichiers ROOT, exécutez :

```shell
python -m pip install "pygemc[root]"
```

### Versions de Python et outils de maillage

Dans la prochaine version, pygemc prendra en charge Python 3.10 à 3.15 (`>=3.10,<3.16`). Son sous-projet Meson
gérera les deux environnements Python de GEMC et des systèmes CLAS12, sélectionnera un interpréteur compatible
parmi ceux installés et installera les dépendances de base lors de l'exécution de `meson install`. La réparation
des maillages et la prévisualisation robuste des opérations booléennes nécessiteront le groupe de dépendances
facultatives `mesh` (`python -m pip install "pygemc[mesh]"`). Si pymeshlab ne propose pas de distribution pour
votre version de Python ou votre plateforme, utilisez un interpréteur Python compatible pour installer ces
dépendances. En leur absence, la prévisualisation des opérations booléennes affichera un avertissement et
utilisera VTK comme solution de repli, moins fiable.

<br/>

## Télécharger une distribution binaire précompilée

Les archives tar binaires contiennent l'exécutable `gemc` et les exemples (mais pas `pygemc`). Les versions
Linux sont disponibles pour `amd64` et `arm64`. La version macOS s'exécute nativement sur Apple Silicon (`arm64`).

Vérifiez les [prérequis logiciels pour l'installation binaire](#software-prerequisites-for-binary-installation)
avant d'extraire le contenu de l'archive tar.

Choisissez d'abord un répertoire d'installation :

```shell
gemc_home=/path/to/gemc
mkdir -p "$gemc_home"
cd "$gemc_home"
```

Exécutez ensuite les commandes de l'onglet correspondant à votre distribution Linux et à l'architecture de
votre processeur. Ces commandes installeront GEMC et les fichiers Geant4 data.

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

Le nom de l'archive macOS inclut les versions de macOS et de Clang de la machine de compilation. Il peut donc
varier au fil du temps. Déterminez le nom exact de l'archive à partir de la version `{{ page.binary_tag }}`,
puis téléchargez-la et extrayez son contenu :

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
Après l'installation, chargez le fichier d'environnement de GEMC dans le shell courant. Ajoutez cette ligne
à `.bashrc` ou `.zshrc` pour disposer de cet environnement dans chaque session du shell :

```shell
source /path/to/gemc/gemc.env
```

Exécutez les commandes suivantes pour vérifier l'installation :

```shell
gemc -v
test_gdynamic_plugin_load
test_gdata_event_verbose
```


<br/>



## Compiler à partir des sources

Geant4 est nécessaire pour compiler GEMC. Pour connaître la liste complète des prérequis, consultez la section
[Prérequis logiciels et installation de Geant4 pour la compilation de
GEMC](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
de l'annexe.

<br/>

### 1. Obtenir les sources

Téléchargez le code :

{% capture tab1 %}
Téléchargez la dernière version publiée :

```shell
git clone -c advice.detachedHead=false --branch {{ page.latest_tag }} {{ page.repo_link }}
cd src
```

{% endcapture %}

{% capture tab2 %}
Clonez le dépôt pour compiler la version de développement mise à jour chaque nuit :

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

### 2. Configurer la compilation et installer GEMC

GEMC utilise le système de compilation [Meson](https://mesonbuild.com) pour la compilation et l'installation.

La phase de **configuration** vérifie la présence des dépendances requises et récupère les bibliothèques
externes. Dans cet exemple, nous utilisons un répertoire `build`.

```shell
meson setup build --prefix=/path/to/install/gemc
```

La phase d'**installation** compile et installe GEMC. Ici, nous utilisons `-q` pour une compilation silencieuse.

```shell
meson install -C build -q
```

Après l'installation, vous pouvez exécuter `meson test -C build` pour tester GEMC dans la configuration
choisie.

<br/>

### Options de compilation

- L'option de configuration `-Droot=enabled` active la prise en charge de ROOT (ROOT doit être installé sur
  votre système).
- L'option de configuration `-Di_test=true` active les interfaces graphiques lors des tests.
- Utilisez `-v` lors de la compilation ou des tests pour obtenir une sortie détaillée.
- Pour supprimer le répertoire de compilation et recommencer, exécutez `rm -rf build` puis relancez la configuration.
- Utilisez `-jN` pour définir le nombre de threads utilisés pendant la compilation.

<br/>

### Après l'installation

Ajoutez les lignes suivantes au fichier de configuration de votre shell (par exemple `~/.bashrc` ou `~/.zshrc`) :

```shell
export PATH=/path/to/install/gemc/bin:/path/to/install/gemc/python_env/bin:$PATH
```

La deuxième entrée de PATH ajoute l'environnement virtuel Python fourni avec GEMC. Ainsi, `python3`
désigne l'interpréteur de cet environnement virtuel, ce qui vous permet d'utiliser `import pygemc`
dans vos scripts.

Vérifiez le simulateur et les outils Python installés à l'aide des commandes suivantes :

```shell
gemc -v
gemc-system-template --help
gemc-analyzer --help
```


<br/>

### Compiler les systèmes de détecteurs CLAS12 à partir des sources

La version 0.3 des systèmes de détecteurs CLAS12
([`clas12-systems`](https://github.com/gemc/clas12-systems)) se compile selon la même procédure avec Meson et
ne nécessite plus d'installation préalable de GEMC. Dans un environnement où seul Geant4 est installé, par
exemple une image Docker [`g4install`](https://github.com/gemc/g4install), Meson compile automatiquement GEMC
à partir du sous-projet `gemc` et l'installe sous le même préfixe. Vous pouvez ainsi installer la géométrie du
détecteur et les plugins en partant de zéro. Seul Geant4 doit être installé au préalable (il n'est jamais
compilé par cette procédure). Meson recherche GEMC en priorité à l'emplacement indiqué explicitement par
`-Duse-gemc-location=<dir>`, puis parmi les installations existantes accessibles via `PATH` ou pkg-config.
En dernier recours, il compile le sous-projet à partir des sources.

```shell
git clone --depth=1 --branch {{ page.latest_ctag }} https://github.com/gemc/clas12-systems
cd clas12-systems
meson setup build --prefix="$PWD/install"   # builds GEMC too if none is installed
meson compile -C build
meson install -C build
```

Dans la prochaine version, si vous compilez CLAS12 avec une installation existante de GEMC, la procédure
installera ou mettra également à jour `pygemc` et ses outils en ligne de commande dans `python_env`, selon
la même arborescence que pour une installation autonome de GEMC.


<br/><br/>

## Exécuter les tutoriels dans JupyterLab

<!-- Upcoming with the next release -->

Pour exécuter les [tutoriels GEMC](/home/#try-gemc-in-your-browser) en local ou sur un cluster, choisissez
Docker ou Apptainer. Les deux utilisent la même image préconstruite.

```shell
# Docker
docker run --rm -p 8888:8888 ghcr.io/gemc/binder-tutorials:latest

# Apptainer
apptainer pull gemc-binder-tutorials.sif docker://ghcr.io/gemc/binder-tutorials:latest
apptainer exec gemc-binder-tutorials.sif jupyter lab --ip=0.0.0.0 --no-browser
```

<br/>

## Exécuter GEMC dans un conteneur Docker

Vous pouvez utiliser Docker pour exécuter GEMC. Les images disponibles sont répertoriées ci-dessous.
Les architectures `arm64` et `amd64` sont toutes deux prises en charge, sauf pour les images Arch Linux,
disponibles uniquement pour `amd64` [^1].

{:.zebra}

| Système d'exploitation | Version de GEMC | Adresse du registre | arm64 | amd64 |
|----|--------------|------------------|-------|-------|
{% for img in site.data.docker.images -%}
| {{ img.id }} {{ img.osversion }} | {{ img.gemcv }} | ```{{ img.tag }}``` | {{ img.arm64 }} | {{ img.amd64 }} |
{% endfor %}

Les adresses ci-dessus renvoient aux images publiées sur [Docker Hub](https://hub.docker.com/r/gemc/gemc)
dans le cadre du programme [Docker-Sponsored Open Source](https://www.docker.com/community/open-source/application/),
qui autorise un nombre illimité de téléchargements anonymes. Ces images sont des copies des images de référence
publiées sur [GitHub Container Registry](https://github.com/gemc/src/pkgs/container/src). Les deux registres
proposent les mêmes contenus et les mêmes étiquettes. Pour télécharger les images depuis GHCR, remplacez le
préfixe `docker.io/gemc/gemc:` par `ghcr.io/gemc/src:` et conservez la même étiquette, par exemple
`ghcr.io/gemc/src:dev-ubuntu-24.04`.

Il est recommandé de monter un répertoire local pour enregistrer et conserver votre travail.
À titre d'exemple, les commandes ci-dessous montent le répertoire local `{{ page.docker_local_mount }}` à
l'emplacement `{{ page.docker_remote_mount }}` dans le conteneur et utilisent l'image
`{{ site.data.docker.images[0].tag }}`.

[^1]: Sur un Mac équipé d'une puce Apple Silicon, ajoutez l'option `--platform linux/amd64` à la commande
`docker run` si vous souhaitez utiliser les images `archlinux amd64`.

<br/>

### Mode de traitement par lots

```
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} {{ site.data.docker.images[0].tag }} bash
```

<br/>

### Interface graphique dans le navigateur

Pour simplifier la session interactive, définissez les variables suivantes. Choisissez votre propre mot de passe :

```shell
VPORTS=(-p 6080:6080 -p 5900:5900)
VNC_PASS=(-e X11VNC_PASSWORD=change-me)
VNC_BIND=(-e VNC_BIND=0.0.0.0)
GEO_FLAGS=(-e GEOMETRY=1920x1200)
```

```shell
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} $VPORTS $VNC_BIND $VNC_PASS $GEO_FLAGS {{ site.data.docker.images[0].tag }}
```

Ouvrez ensuite [`http://localhost:6080/vnc.html`](http://localhost:6080/vnc.html) dans votre navigateur pour
accéder à l'interface graphique.

<br/>



## Exécuter GEMC avec Apptainer

Sous Linux, vous pouvez utiliser `apptainer` (anciennement `singularity`) pour exécuter des conteneurs Docker.
Il est compatible avec les images Docker ci-dessus. Son fonctionnement est similaire à celui de Docker, mais
vous devez charger explicitement le script du point d'entrée dans le shell courant.

```
apptainer exec --cleanenv --bind {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} docker://{{ site.data.docker.images[0].tag }} bash
```

Puis :

```
source /usr/local/bin/docker-entrypoint.sh
gemc -v
```

<br/>

> [!WARNING]
> L'interface graphique, en particulier les fenêtres OpenGL, risque de ne pas fonctionner correctement dans
> Apptainer lorsque vous vous connectez par l'intermédiaire d'un hôte distant.


<br/>

<blockquote class="doc-important" markdown="1">
**Remarque**

Apptainer utilise par défaut un répertoire de cache pour stocker les images. Si ce répertoire est plein,
choisissez un emplacement disposant de suffisamment d'espace disque pour le cache et les fichiers temporaires.
Par exemple, affectez à `sim_cache` le chemin d'un répertoire disposant de suffisamment d'espace :

```shell
	export sif_cache=/path/to/$USER/cache
```

Définissez ensuite les variables suivantes :

```shell
	export APPTAINER_CACHEDIR=$sif_cache/apptainer-cache
	export APPTAINER_TMPDIR=$sif_cache/apptainer-tmp
	export TMPDIR=$sif_cache/apptainer-tmp
```

puis relancez Apptainer.
</blockquote>


<br/><br/>

### Notes de version

- `gemc` [{{ page.latest_tag }}][gemc-release] {{ page.latest_release_date }}{: .meta }
- `pygemc` [{{ page.latest_pytag }}][pygemc-release] {{ page.latest_prelease_date }}{: .meta }
- `clas12-systems` [{{ page.latest_ctag }}][clas12-release] {{ page.latest_crelease_date }}{: .meta }
- [`dev`]({{ page.release_notes }}/tag/{{ page.development_tag }}) {{ page.development_release_date }}{: .meta }


<br/><br/><br/>

# Annexe

### Licence

Consultez les [conditions de licence](/home/license/).

<br/>


[gemc-release]: {{ page.release_notes }}/tag/{{ page.latest_tag }}
[pygemc-release]: {{ page.prelease_notes }}/tag/{{ page.latest_pytag }}
[clas12-release]: {{ page.crelease_notes }}/tag/{{ page.latest_ctag }}

<br/>

### Prérequis propres à certaines fonctionnalités

La [lecture en continu (streaming readout)](/home/documentation/sro/plugins/) nécessite les interfaces SRO de
GEMC 0.5 et les plugins de l'expérience recompilés avec la même installation de GEMC. L'encodeur JLAB de FT-Cal
fait partie de `clas12-systems`. L'installation de `pygemc` seul ne fournit pas l'implémentation native de SRO.

Les [exemples sur les vertex et les angles](/home/examples/basic/generator_manipulations)
comprennent 11 cartes de pilotage et des graphiques préconfigurés dans Analyzer. Utilisez GEMC 0.5 ou une
version ultérieure. Les graphiques de l'interface graphique nécessitent Qt Charts. Les simulations en mode
batch et les vérifications des fichiers CSV de ces exemples fonctionnent également sans Qt Charts.

Dans la prochaine version, les outils Qt Linguist compileront les catalogues de traduction de l'interface
graphique lors de la compilation de GEMC. Les données de traduction de Qt permettront de traduire les boîtes
de dialogue standard. Les commandes d'installation des paquets ci-dessous incluent ces deux composants.
La version de Qt distribuée par Homebrew fournit ces outils et ces catalogues. La langue de l'interface
graphique sera détectée automatiquement. Vous pourrez imposer une autre langue avec l'option `-language=<code>`.


<br/>

## Prérequis logiciels pour l'installation binaire

<br/>

L'installation à partir d'une archive tar binaire ne nécessite que les paquets indispensables à l'exécution
de `gemc` et les outils permettant de télécharger l'archive et d'en extraire le contenu. ROOT a été
volontairement exclu de cette liste.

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

Le binaire est lié aux bibliothèques Qt, SQLite, expat, zlib et TBB fournies par Homebrew. XQuartz fournit
l'environnement d'exécution X11/OpenGL utilisé pour la visualisation.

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

## Prérequis logiciels et installation de Geant4 pour la compilation de GEMC

<br/>

- Outils de compilation et compilateurs :

    - Un compilateur C++ et une bibliothèque standard prenant en charge C++20 pour GEMC 0.5 ou une version
      ultérieure (GCC 11+, Clang 13+ ou Apple Clang 14+). Chaque plateforme prise en charge fournit déjà un
      compilateur compatible
    - [CMake](https://cmake.org) 3.16 ou une version ultérieure
    - [Meson](https://mesonbuild.com) 1.10.1 ou une version ultérieure

<br/>

- Paquets système (généralement installés avec le gestionnaire de paquets de votre système) :

    - expat : 2.0.1 ou une version ultérieure
    - zlib : 1.2.3 ou une version ultérieure
    - [Qt6](https://www.qt.io) : 6.4.2 ou une version ultérieure (requis pour l'interface graphique). SVG
      fournit les icônes de la barre d'outils et Charts permet d'utiliser Analyzer dans l'interface graphique.
      Ces deux modules sont facultatifs
    - [ROOT](https://root.cern) : 6.36.04 ou une version ultérieure (facultatif, requis pour la sortie au format ROOT)

<br/>

Commandes d'installation en une ligne des paquets de base et de leurs dépendances sous macOS et sur quelques
distributions Linux courantes :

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

- Bibliothèques externes compilées à partir des sources avec la même version de la norme C++ que GEMC
  (C++20 pour GEMC 0.5 ou une version ultérieure) :

    - [CLHEP](https://proj-clhep.web.cern.ch/proj-clhep/) : 2.4.6.0 ou une version ultérieure
    - [Xerces-C](https://xerces.apache.org/xerces-c/) : 3.2 ou une version ultérieure
    - [Geant4](https://geant4.web.cern.ch) : 11.3.2 ou une version ultérieure

<br/>

> [!IMPORTANT]
> GEMC peut utiliser n'importe quelle installation personnalisée de `CLHEP`, de `Xerces-C` et de `Geant4`.
> **Nous recommandons toutefois d'utiliser le dépôt [g4install](https://github.com/gemc/g4install) pour installer Geant4**,
> car il permet de faire coexister plusieurs versions de Geant4 et fournit des scripts d'installation.

<br/>

## Plateformes prises en charge et testées

- macOS : 26 (Apple Silicon, `arm64`)
  {% for img in site.data.docker.images -%}
  {% if img.gemcv == "dev" %}
- {{ img.id }}: {{ img.osversion }}
  {% endif %}>
  {% endfor %}

<br/>
<br/>
<br/>
