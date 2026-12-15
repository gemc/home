---
layout: default
title: "インストール"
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
lang: ja
human_reviewed: false
---

### ライセンス

[ライセンス条件](/home/license/)を参照してください。

<br/>

### リリースノート

- `gemc` [{{ page.latest_tag }}][gemc-release] {{ page.latest_release_date }}{: .meta }
- `pygemc` [{{ page.latest_pytag }}][pygemc-release] {{ page.latest_prelease_date }}{: .meta }
- `clas12-systems` [{{ page.latest_ctag }}][clas12-release] {{ page.latest_crelease_date }}{: .meta }
- [`dev`]({{ page.release_notes }}/tag/{{ page.development_tag }}) {{ page.development_release_date }}{: .meta }

[gemc-release]: {{ page.release_notes }}/tag/{{ page.latest_tag }}
[pygemc-release]: {{ page.prelease_notes }}/tag/{{ page.latest_pytag }}
[clas12-release]: {{ page.crelease_notes }}/tag/{{ page.latest_ctag }}

<br/>

[ストリーミング読み出し](/home/documentation/sro/plugins/)には、GEMC 0.5 の SRO インターフェイスと、同一の GEMC
インストールに対して再ビルドした実験用プラグインが必要です。FT-Cal の JLAB エンコーダは
`clas12-systems` に属します。`pygemc` のみをインストールしてもネイティブの SRO 実装は提供されません。

[頂点と角度に関する例](/home/examples/basic/generator_manipulations)
には、11 個のステアリングカードと準備済みの Analyzer プロットが含まれています。GEMC 0.5 以降を使用してください。GUI
プロットには Qt Charts が必要です。これらの例のバッチシミュレーションと CSV チェックは Qt Charts がなくても動作します。

次のリリースで導入予定: Qt Linguist ツールがビルド時に GUI 言語カタログをコンパイルし、Qt の翻訳データが標準ダイアログを
ローカライズします。以下のパッケージインストールコマンドには両方が含まれます。Homebrew の Qt はこれらのツールとカタログを提供します。GUI
の言語は自動検出されますが、必要に応じて `-language=<code>` で上書きできます。

## 目次

- [Python API のインストール](#install-the-python-api)
- [コンパイル済みバイナリ配布物のダウンロード](#download-a-precompiled-binary-distribution)
- [インストール済みの例のコピー](#copy-an-installed-example)
- [ソースからのビルド](#build-from-source)
- [Docker コンテナでの実行](#run-in-a-docker-container)
- [Apptainer を使用した実行](#run-using-apptainer)

- *付録*:
  - [バイナリインストールに必要なソフトウェア](#software-prerequisites-for-binary-installation)
  - [GEMC のビルドに必要なソフトウェアと Geant4
    のインストール](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
  - [サポート対象およびテスト済みのプラットフォーム](#supported-and-tested-platforms)

<br/><br/>

## Python API のインストール

<br/>

`pygemc` は [PyPI](https://pypi.org/project/pygemc/) から入手できます。
直接 `pip` でインストールする場合は、仮想環境内で Python 3.10〜3.14 を使用してください。macOS では
`brew install python@3.14` を使用し、環境を作成する際にはバージョン指定のない `python3` ではなく `python3.14` を選択してください。

次のリリースで導入予定: pygemc は Python 3.10〜3.15（`>=3.10,<3.16`）をサポートします。pygemc の Meson サブプロジェクトが、
GEMC と CLAS12 検出器システムの両方の Python 環境を管理し、インストール済みのサポート対象インタープリタを選択して、
`meson install` 時にコア依存パッケージをインストールします。メッシュ修復と安定したブール演算プレビューには、
オプションの `mesh` extra（`python -m pip install "pygemc[mesh]"`）が必要です。お使いのバージョン／プラットフォーム向けの
pymeshlab 配布物がない場合は、この extra に対応した Python インタープリタを使用してください。この extra がない場合、
ブール演算プレビューは警告を出し、信頼性の低い VTK フォールバックを使用します。

環境を作成して有効化します:

```shell
python3 -m venv ~/venv/pygemc
source ~/venv/pygemc/bin/activate
python -m pip install pygemc
```

PyVista の VTK エクスポートで使用されるオプションの Jupyter モジュールは、次のコマンドでインストールできます:

```shell
python -m pip install "pygemc[jupyter]"
```

ROOT ファイル解析用のオプションの依存パッケージは、次のコマンドでインストールできます:

```shell
python -m pip install "pygemc[root]"
```

[PyPI](https://pypi.org/project/pygemc/) からのインストールには `gemc` 実行ファイルは含まれませんが、ジオメトリの作成・可視化や
結果の解析には使用できます。

<br/>

## コンパイル済みバイナリ配布物のダウンロード

バイナリ tarball には `gemc` 実行ファイルと例が含まれます（ただし `pygemc` は含まれません）。Linux ビルドは
`amd64` および `arm64` 向けに提供されます。macOS ビルドは Apple Silicon（`arm64`）ネイティブです。

tarball を展開する前に、必ず[バイナリインストールに必要なソフトウェア](#software-prerequisites-for-binary-installation)
を確認してください。

まずインストール先ディレクトリを選択します:

```shell
gemc_home=/path/to/gemc
mkdir -p "$gemc_home"
cd "$gemc_home"
```

次に、お使いの Linux ディストリビューションと CPU アーキテクチャに一致するタブのコマンドを使用します。
これにより GEMC と Geant4 data ファイルがインストールされます。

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

macOS のアセットにはビルドホストの macOS と Clang のバージョンが付くため、正確な名前は時期によって変わります。
`{{ page.binary_tag }}` リリースから該当する名前を取得し、ダウンロードして展開します:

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
インストール後、GEMC 環境ファイルを source で読み込みます。すべてのシェルで利用できるようにするには、この行を
`.bashrc` または `.zshrc` に追加してください:

```shell
source /path/to/gemc/gemc.env
```

いくつかのチェックを実行してインストールを検証します:

```shell
gemc -v
test_gdynamic_plugin_load
test_gdata_event_verbose
```


<br/>

## インストール済みの例のコピー

`gemc-example` ヘルパーは、ソースからインストールした GEMC とバイナリ配布物に同梱されています。Python 3 が必要です。
ジオメトリスクリプトの実行には、現在有効な Python 環境に `pygemc` がインストールされていることも必要です。

{% include notes/example-copy-note.md example="basic/b1" %}

```shell
gemc-example basic/b1
cd b1
./b1.py
gemc b1.yaml -n=10
```

<br/>

## ソースからのビルド

GEMC をビルドするには Geant4 が必要です。要件の完全な一覧については、付録の
[GEMC のビルドに必要なソフトウェアと Geant4
のインストール](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
を確認してください。

<br/>

### 1. ソースの取得

コードをダウンロードします:

{% capture tab1 %}
最新リリースをダウンロードします:

```shell
git clone -c advice.detachedHead=false --branch {{ page.latest_tag }} {{ page.repo_link }}
cd src
```

{% endcapture %}

{% capture tab2 %}
ナイトリー開発版をビルドするには、リポジトリをクローンします:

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

### 2. ビルドの設定と GEMC のインストール

GEMC のコンパイルとインストールには [Meson](https://mesonbuild.com) ビルドシステムを使用します。

**セットアップ**フェーズでは、必要な依存関係を確認し、外部ライブラリを取得します。
ここでは `build` ディレクトリを使用します。

```shell
meson setup build --prefix=/path/to/install/gemc
```

**インストール**フェーズでは GEMC をビルドしてインストールします。ここではビルド時の出力を抑えるために `-q` を使用します。

```shell
meson install -C build -q
```

インストール後、必要に応じて `meson test -C build` を実行し、設定済みの GEMC ビルドをテストできます。

<br/>

### ビルドオプション

- セットアップオプション `-Droot=enabled` を指定すると ROOT サポートが追加されます（システムに ROOT がインストールされている必要があります）。
- セットアップオプション `-Di_test=true` を指定すると、テストで GUI インターフェイスが有効になります。
- ビルド／テスト時に `-v` を使用すると詳細な出力が得られます。
- ビルドディレクトリを削除してやり直すには、`rm -rf build` を実行してからセットアップを再実行してください。
- コンパイル時のスレッド数を設定するには `-jN` を使用します。

<br/>

### インストール後の設定

次の行をシェル設定ファイル（例: `~/.bashrc` または `~/.zshrc`）に追加してください:

```shell
export PATH=/path/to/install/gemc/bin:/path/to/install/gemc/python_env/bin:$PATH
```

2 番目の PATH エントリは同梱の Python 仮想環境を追加するもので、これにより `python3` が仮想環境の
インタープリタを指すようになり、スクリプト内で `import pygemc`
が利用できるようになります。

インストールされたシミュレータと Python ツールを次のコマンドで確認します:

```shell
gemc -v
gemc-system-template --help
gemc-analyzer --help
```


<br/>

### CLAS12 検出器システムのソースからのビルド

CLAS12 検出器システム
（[`clas12-systems`](https://github.com/gemc/clas12-systems)）0.3 は、同じ Meson の手順でビルドでき、事前に
GEMC をインストールする必要がなくなりました。Geant4 のみが用意された環境、例えば
[`g4install`](https://github.com/gemc/g4install) の Docker イメージでは、ビルド時に `gemc`
サブプロジェクトから GEMC が自動的にコンパイルされ、同じインストール先プレフィックスにインストールされるため、検出器のジオメトリと
プラグインをゼロからインストールできます。事前に用意する必要があるのは Geant4 だけです（Geant4 自体はビルドされません）。
GEMC は、明示的な `-Duse-gemc-location=<dir>`、`PATH`/pkg-config で見つかるインストール済みの GEMC、
ソースからビルドするサブプロジェクトの順に優先して選択されます。

```shell
git clone --depth=1 --branch {{ page.latest_ctag }} https://github.com/gemc/clas12-systems
cd clas12-systems
meson setup build --prefix="$PWD/install"   # builds GEMC too if none is installed
meson compile -C build
meson install -C build
```

次のリリースで導入予定: インストール済みの GEMC に対してビルドする場合、CLAS12 のビルド時に `python_env` 配下の
`pygemc` とそのコマンドラインツールもインストールまたは更新され、GEMC を単独でインストールした場合と同じ
ディレクトリ構成になります。


<br/><br/>

## Docker コンテナでの実行

Docker を使って GEMC を実行できます。利用可能なイメージは以下のとおりです。
`arm64` と `amd64` の両方がサポートされています（`amd64` のみの Arch Linux イメージを除く [^1]）。

{:.zebra}

| OS | GEMC バージョン | レジストリアドレス | arm64 | amd64 |
|----|--------------|------------------|-------|-------|
{% for img in site.data.docker.images -%}
| {{ img.id }} {{ img.osversion }} | {{ img.gemcv }} | ```{{ img.tag }}``` | {{ img.arm64 }} | {{ img.amd64 }} |
{% endfor %}

上記のアドレスは [Docker Hub](https://hub.docker.com/r/gemc/gemc) のイメージを指しており、
[Docker-Sponsored Open Source](https://www.docker.com/community/open-source/application/) プログラムを通じて
公開されているため、匿名で無制限にプルできます。これらは正式な
[GitHub Container Registry](https://github.com/gemc/src/pkgs/container/src) のビルドをミラーしたものです。2 つのレジストリは
同一の内容とタグを持ちます。代わりに GHCR からプルするには、`docker.io/gemc/gemc:` プレフィックスを
`ghcr.io/gemc/src:` に置き換え、同じタグを使用します。例: `ghcr.io/gemc/src:dev-ubuntu-24.04`。

作業内容を保存・保管するために、ローカルディレクトリをバインドすることを推奨します。
以下のコマンド例では、コンテナのパス `{{ page.docker_remote_mount }}` を
`{{ page.docker_local_mount }}` にバインドし、イメージ `{{ site.data.docker.images[0].tag }}` を使用します。

[^1]: Apple Silicon Mac で使用する場合、`docker run` コマンドにオプション `--platform linux/amd64` を追加すると、
`archlinux amd64` イメージを使用できます。

<br/>

### バッチモード

```
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} {{ site.data.docker.images[0].tag }} bash
```

<br/>

### ブラウザのグラフィカルインターフェイス

対話セッションで使用するため、次の変数を設定します。パスワードは任意のものを指定してください:

```shell
VPORTS=(-p 6080:6080 -p 5900:5900)
VNC_PASS=(-e X11VNC_PASSWORD=change-me)
VNC_BIND=(-e VNC_BIND=0.0.0.0)
GEO_FLAGS=(-e GEOMETRY=1920x1200)
```

```shell
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} $VPORTS $VNC_BIND $VNC_PASS $GEO_FLAGS {{ site.data.docker.images[0].tag }}
```

次に、ブラウザで [`http://localhost:6080/vnc.html`](http://localhost:6080/vnc.html) にアクセスすると、
グラフィカルインターフェイスを利用できます。

<br/>



## Apptainer を使用した実行

Linux ホストでは `apptainer`（旧称 `singularity`）を使って Docker コンテナを実行できます。
上記の Docker イメージを使用できます。Docker と同様に動作しますが、エントリポイントを明示的に
source で読み込む必要があります。

```
apptainer exec --cleanenv --bind {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} docker://{{ site.data.docker.images[0].tag }} bash
```

次に:

```
source /usr/local/bin/docker-entrypoint.sh
gemc -v
```

<br/>

> [!WARNING]
> リモートホスト経由で接続した場合、Apptainer ではグラフィカルインターフェイス、特に OpenGL ウィンドウが
> 正しく動作しないことがあります。


<br/>

<blockquote class="doc-important" markdown="1">
**注記**

Apptainer はイメージを保存するためにデフォルトのキャッシュディレクトリを使用します。これがいっぱいになった場合は、キャッシュおよび
一時ディレクトリを十分なディスク容量のある場所に設定してください。
例えば、`sim_cache` を十分な容量のある場所に設定します:

```shell
	export sif_cache=/path/to/$USER/cache
```

次にこれらの変数を設定します:

```shell
	export APPTAINER_CACHEDIR=$sif_cache/apptainer-cache
	export APPTAINER_TMPDIR=$sif_cache/apptainer-tmp
	export TMPDIR=$sif_cache/apptainer-tmp
```

その後、apptainer を再度実行します。
</blockquote>


<br/><br/><br/>

# 付録

<br/>

## バイナリインストールに必要なソフトウェア

<br/>

バイナリ tarball からのインストールには、`gemc` 実行ファイルが必要とするランタイムパッケージと、アーカイブのダウンロードおよび展開に
使用するツールのみが必要です。ROOT は意図的にこの一覧から除外されています。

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

このバイナリは Homebrew の Qt、SQLite、expat、zlib、TBB にリンクされています。可視化に使用される X11/OpenGL
ランタイムは XQuartz が提供します。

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

## GEMC のビルドに必要なソフトウェアと Geant4 のインストール

<br/>

- ビルドツールとコンパイラ:

    - GEMC 0.5 以降では C++20 をサポートする C++ コンパイラと標準ライブラリ — GCC 11+、Clang 13+、または
      Apple Clang 14+。サポート対象のすべてのプラットフォームには、すでに要件を満たすコンパイラが同梱されています
    - [CMake](https://cmake.org) 3.16 以降
    - [Meson](https://mesonbuild.com) 1.10.1 以降

<br/>

- システムパッケージ（通常はシステムのパッケージマネージャでインストールします）:

    - expat: 2.0.1 以上
    - zlib: 1.2.3 以上
    - [Qt6](https://www.qt.io): 6.4.2 以上（GUI に必須）。SVG はツールバーのアイコンを提供し、Charts は GUI の
      Analyzer を有効にしますが、どちらのモジュールもオプションです
    - [ROOT](https://root.cern): 6.36.04 以上（オプション。ROOT 出力には必須）

<br/>

macOS および一部の主要な Linux ディストリビューションで、基本パッケージと依存パッケージをインストールするための 1 行コマンド:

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
libx11 libxext libxmu libxt libxpm libxft libxrender xorg-server-xvfb xorg-xrandr \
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

- GEMC と同じ C++ 標準（GEMC 0.5 以降では C++20）を使用してソースからコンパイルする外部ライブラリ:

    - [CLHEP](https://proj-clhep.web.cern.ch/proj-clhep/): 2.4.6.0 以上
    - [Xerces-C](https://xerces.apache.org/xerces-c/): 3.2 以上
    - [Geant4](https://geant4.web.cern.ch): 11.3.2 以上

<br/>

> [!IMPORTANT]
> GEMC は任意のカスタムインストールの `CLHEP`/`Xerces-C`/`Geant4` を使用できますが、
> **Geant4 のインストールには [g4install](https://github.com/gemc/g4install) リポジトリの使用を推奨します**。
> 複数の Geant4 バージョンを共存させる仕組みとインストールスクリプトが提供されているためです。

<br/>

## サポート対象およびテスト済みのプラットフォーム

- macOS: 26（Apple Silicon、`arm64`）
  {% for img in site.data.docker.images -%}
  {% if img.gemcv == "dev" %}
- {{ img.id }}: {{ img.osversion }}
  {% endif %}>
  {% endfor %}

<br/>
<br/>
<br/>
