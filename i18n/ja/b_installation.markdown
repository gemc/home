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

<!-- Upcoming with the next release -->

## GEMC を始める

GEMC を初めて使う方は、[ブラウザでノートブックを試してみてください](/home/#try-gemc-in-your-browser)。
何もインストールせずに、設定を変更してシミュレーションを実行できます。

ローカルで作業する場合は、`gemc` でシミュレーションを実行し、`pygemc` でジオメトリの設計や結果の解析を行います。
ほとんどのサンプルでは両方を使用します。バイナリ配布版をダウンロードする場合は、Python パッケージを別途インストールしてください。

| 目的                             | 最初のステップ                                                            |
|---------------------------------|---------------------------------------------------------------------------|
| 自分のコンピュータでシミュレーションを実行する | [GEMC をダウンロード](#download-a-precompiled-binary-distribution)              |
| ジオメトリを設計する、またはデータを解析する | [pygemc をインストール](#install-the-python-api)                                 |
| ノートブックをローカルで実行する            | [JupyterLab](#run-the-tutorials-in-jupyterlab)                            |
| コンテナを使用する                      | [Docker](#run-in-a-docker-container) または [Apptainer](#run-using-apptainer) |
| GEMC 自体を開発する                    | [ソースからビルド](#build-from-source)                                   |


両方のコンポーネントを用意したら、[最初のシミュレーションを実行してみましょう](/home/documentation/quickstart/)。

<br/>

## 目次

- [Python API をインストール](#install-the-python-api)
- [コンパイル済みのバイナリ配布版をダウンロード](#download-a-precompiled-binary-distribution)
- [ソースからビルド](#build-from-source)
- [JupyterLab でチュートリアルを実行](#run-the-tutorials-in-jupyterlab)
- [Docker コンテナで実行](#run-in-a-docker-container)
- [Apptainer を使って実行](#run-using-apptainer)
- [リリースノート](#release-notes)と[ライセンス](#license)
- *付録*:
  - [バイナリ版のインストールに必要なソフトウェア](#software-prerequisites-for-binary-installation)
  - [GEMC のビルドに必要なソフトウェアと Geant4 の
    インストール](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
  - [サポート対象のテスト済みプラットフォーム](#supported-and-tested-platforms)

<br/><br/>

## Python API をインストール

<br/>

`pygemc` は [PyPI](https://pypi.org/project/pygemc/) から入手できます。
`pip` で直接インストールする場合は、仮想環境で Python 3.10〜3.14 を使用してください。macOS では、
`brew install python@3.14` を実行し、仮想環境の作成時にバージョン指定のない `python3` ではなく `python3.14` を使用してください。

仮想環境を作成して有効化します。

```shell
python3 -m venv ~/venv/pygemc
source ~/venv/pygemc/bin/activate
python -m pip install pygemc
```

### PyVista をインストール

Python パッケージには、ジオメトリを確認するための `pyvista` が含まれています。Jupyter で VTK 形式にエクスポートするには、
同じ環境にオプションのノートブック用ツールを追加してください。

```shell
python -m pip install "pygemc[jupyter]"
```

ROOT ファイルの解析に必要なオプションの依存パッケージは、次のコマンドでインストールできます。

```shell
python -m pip install "pygemc[root]"
```

### Python のバージョンとメッシュツール

次のリリースでは、pygemc は Python 3.10〜3.15（`>=3.10,<3.16`）をサポートする予定です。pygemc の Meson サブプロジェクトは、
GEMC と CLAS12 検出器システムの両方の Python 環境を管理し、インストール済みのインタープリタから対応バージョンを選択し、
`meson install` の実行時に基本の依存パッケージをインストールします。メッシュの修復と信頼性の高いブール演算のプレビューには、
オプションの依存パッケージ群 `mesh`（`python -m pip install "pygemc[mesh]"`）が必要です。お使いの Python の
バージョンやプラットフォーム向けに pymeshlab が配布されていない場合は、このオプションに対応する Python
インタープリタを使用してください。`mesh` がない場合、ブール演算のプレビュー時に警告が表示され、信頼性のやや低い VTK による代替処理が使用されます。

<br/>

## コンパイル済みのバイナリ配布版をダウンロード

バイナリ配布版の tar アーカイブには、`gemc` 実行ファイルとサンプルが含まれています（`pygemc` は含まれません）。Linux 版は
`amd64` と `arm64` 向けに提供され、macOS 版は Apple Silicon（`arm64`）でネイティブに動作します。

tar アーカイブを展開する前に、必ず[バイナリ版のインストールに必要なソフトウェア](#software-prerequisites-for-binary-installation)
を確認してください。

まず、インストール先のディレクトリを選択します。

```shell
gemc_home=/path/to/gemc
mkdir -p "$gemc_home"
cd "$gemc_home"
```

次に、お使いの Linux ディストリビューションと CPU アーキテクチャに対応するタブのコマンドを実行します。
これにより、GEMC と Geant4 data ファイルがインストールされます。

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

macOS 版の配布ファイル名にはビルド環境の macOS と Clang のバージョンが含まれるため、正確なファイル名は随時変わります。
`{{ page.binary_tag }}` リリースからファイル名を取得して、ダウンロードし、展開してください。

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
インストール後、source コマンドで GEMC の環境設定ファイルを読み込んでください。どのシェルでも GEMC を使用できるようにするには、
次の行を `.bashrc` または `.zshrc` に追加します。

```shell
source /path/to/gemc/gemc.env
```

次のコマンドを実行して、正常にインストールされたことを確認します。

```shell
gemc -v
test_gdynamic_plugin_load
test_gdata_event_verbose
```


<br/>



## ソースからビルド

[ビルドに必要なソフトウェア](#software-prerequisites-and-geant4-installation-for-the-gemc-build)をインストールしてください。
Geant4 に関しては、%%PATH%% に `geant4-config` があれば GEMC の要件を満たします。ビルドの設定を行う前に
`geant4-config --version` を実行し、Geant4 11.3.2 以降のバージョンが表示されることを確認してください。

<br/>

### 1. ソースを取得する

ソースコードをダウンロードします。

{% capture tab1 %}
最新リリースをダウンロードします。

```shell
git clone -c advice.detachedHead=false --branch {{ page.latest_tag }} {{ page.repo_link }}
cd src
```

{% endcapture %}

{% capture tab2 %}
ナイトリー開発版をビルドするには、リポジトリをクローンします。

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

### 2. ビルドを設定して GEMC をインストールする

GEMC のコンパイルとインストールには、ビルドシステム [Meson](https://mesonbuild.com) を使用します。

**setup** フェーズでは、必要な依存関係を確認し、外部ライブラリを取得します。
ここでは `build` ディレクトリを使用します。

```shell
meson setup build --prefix=/path/to/install/gemc
```

**install** フェーズでは、GEMC をビルドしてインストールします。ここではビルド時の出力を抑えるために `-q` を使用します。

```shell
meson install -C build -q
```

必要に応じて、インストール後に `meson test -C build` を実行し、設定した構成でビルドした GEMC をテストできます。

<br/>

### ビルドオプション

- setup オプション `-Droot=enabled` を指定すると、ROOT サポートが追加されます（システムに ROOT がインストールされている必要があります）。
- setup オプション `-Di_test=true` を指定すると、テストで GUI が有効になります。
- ビルド時やテスト時に `-v` を指定すると、詳細な情報が出力されます。
- ビルドディレクトリを削除して最初からやり直すには、`rm -rf build` を実行してから setup を再実行してください。
- コンパイル時のスレッド数を設定するには `-jN` を使用します。

<br/>

### インストール後の設定

次の行をシェルの設定ファイル（`~/.bashrc` や `~/.zshrc` など）に追加してください。

```shell
export PATH=/path/to/install/gemc/bin:/path/to/install/gemc/python_env/bin:$PATH
```

PATH の 2 番目のエントリで、同梱の Python 仮想環境を検索パスに追加します。これにより、`python3` で
仮想環境のインタープリタが起動するようになり、スクリプト内で `import pygemc` を
使用できるようになります。

次のコマンドで、インストールしたシミュレータと Python ツールの動作を確認します。

```shell
gemc -v
gemc-system-template --help
gemc-analyzer --help
```


<br/>

### CLAS12 検出器システムをソースからビルド

CLAS12 検出器システム
（[`clas12-systems`](https://github.com/gemc/clas12-systems)）0.3 は、同じ Meson の手順でビルドでき、
GEMC を事前にインストールする必要がなくなりました。Geant4 のみをインストールした環境（例えば
[`g4install`](https://github.com/gemc/g4install) の Docker イメージ）では、ビルド時に `gemc` サブプロジェクトから
GEMC が自動的にコンパイルされ、同じインストール先プレフィックスにインストールされます。このため、検出器のジオメトリとプラグインを
ゼロからインストールできます。事前にインストールしておく必要があるのは Geant4 のみです（Geant4 はビルドされません）。
使用する GEMC は、`-Duse-gemc-location=<dir>` で明示的に指定したもの、`PATH` または pkg-config で検出した
インストール済みのもの、ソースからビルドするサブプロジェクトの順に選択されます。

```shell
git clone --depth=1 --branch {{ page.latest_ctag }} https://github.com/gemc/clas12-systems
cd clas12-systems
meson setup build --prefix="$PWD/install"   # builds GEMC too if none is installed
meson compile -C build
meson install -C build
```

次のリリースでは、インストール済みの GEMC を使って CLAS12 をビルドする際に、`python_env` 配下の
`pygemc` とそのコマンドラインツールもインストールまたは更新される予定です。これにより、GEMC を単独でインストールした場合と
同じディレクトリ構成になります。


<br/><br/>

## JupyterLab でチュートリアルを実行

<!-- Upcoming with the next release -->

[GEMC チュートリアル](/home/#try-gemc-in-your-browser)をローカルまたはクラスタ上で実行するには、Docker または
Apptainer を選択してください。どちらも同じビルド済みイメージを使用します。

```shell
# Docker
docker run --rm -p 8888:8888 ghcr.io/gemc/binder-tutorials:latest

# Apptainer
apptainer pull gemc-binder-tutorials.sif docker://ghcr.io/gemc/binder-tutorials:latest
apptainer exec gemc-binder-tutorials.sif jupyter lab --ip=0.0.0.0 --no-browser
```

<br/>

## Docker コンテナで実行

Docker を使って GEMC を実行できます。利用可能なイメージを以下に示します。
`arm64` と `amd64` の両方に対応しています（Arch Linux イメージは `amd64` のみ [^1]）。

{:.zebra}

| OS | GEMC バージョン | レジストリのアドレス | arm64 | amd64 |
|----|--------------|------------------|-------|-------|
{% for img in site.data.docker.images -%}
| {{ img.id }} {{ img.osversion }} | {{ img.gemcv }} | ```{{ img.tag }}``` | {{ img.arm64 }} | {{ img.amd64 }} |
{% endfor %}

上記のアドレスは、[Docker Hub](https://hub.docker.com/r/gemc/gemc) 上のイメージを指しています。これらのイメージは
[Docker-Sponsored Open Source](https://www.docker.com/community/open-source/application/) プログラムを通じて
公開されており、匿名で無制限にプルできます。これらは正規の配布元である
[GitHub Container Registry](https://github.com/gemc/src/pkgs/container/src) のビルドのミラーで、
両レジストリの内容とタグは同一です。GHCR からプルするには、`docker.io/gemc/gemc:` プレフィックスを
`ghcr.io/gemc/src:` に置き換え、タグはそのままにします。例えば `ghcr.io/gemc/src:dev-ubuntu-24.04` となります。

作業内容を保存して保持するには、ローカルディレクトリをバインドマウントすることをお勧めします。
以下のコマンド例では、コンテナ内のパス `{{ page.docker_remote_mount }}` を
`{{ page.docker_local_mount }}` にバインドし、イメージ `{{ site.data.docker.images[0].tag }}` を使用します。

[^1]: Apple Silicon 搭載の Mac で `archlinux amd64` イメージを使用する場合は、`docker run` コマンドに
`--platform linux/amd64` オプションを追加してください。

<br/>

### バッチモード

```
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} {{ site.data.docker.images[0].tag }} bash
```

<br/>

### ブラウザで利用できるグラフィカルインターフェース

対話型セッションで使用する変数を次のように設定します。パスワードはご自身で決めてください。

```shell
VPORTS=(-p 6080:6080 -p 5900:5900)
VNC_PASS=(-e X11VNC_PASSWORD=change-me)
VNC_BIND=(-e VNC_BIND=0.0.0.0)
GEO_FLAGS=(-e GEOMETRY=1920x1200)
```

```shell
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} $VPORTS $VNC_BIND $VNC_PASS $GEO_FLAGS {{ site.data.docker.images[0].tag }}
```

次に、ブラウザで [`http://localhost:6080/vnc.html`](http://localhost:6080/vnc.html) を開くと、
グラフィカルインターフェースにアクセスできます。

<br/>



## Apptainer を使って実行

Linux ホストでは、`apptainer`（旧称 `singularity`）を使って Docker コンテナを実行できます。
上記の Docker イメージも使用できます。実行方法は Docker とほぼ同じですが、エントリポイントのスクリプトを
source コマンドで明示的に読み込む必要があります。

```
apptainer exec --cleanenv --bind {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} docker://{{ site.data.docker.images[0].tag }} bash
```

続いて、次のコマンドを実行します。

```
source /usr/local/bin/docker-entrypoint.sh
gemc -v
```

<br/>

> [!WARNING]
> リモートホスト経由で接続すると、Apptainer ではグラフィカルインターフェース、特に OpenGL ウィンドウが
> 正常に動作しないことがあります。


<br/>

<blockquote class="doc-important" markdown="1">
**注記**

Apptainer は、デフォルトのキャッシュディレクトリにイメージを保存します。空き容量がなくなった場合は、
キャッシュディレクトリと一時ディレクトリを、十分な空き容量のある場所に設定してください。
例えば、`sim_cache` に十分な空き容量のある場所を指定します。

```shell
	export sif_cache=/path/to/$USER/cache
```

次に、以下の変数を設定します。

```shell
	export APPTAINER_CACHEDIR=$sif_cache/apptainer-cache
	export APPTAINER_TMPDIR=$sif_cache/apptainer-tmp
	export TMPDIR=$sif_cache/apptainer-tmp
```

その後、apptainer を再度実行します。
</blockquote>


<br/><br/>

### リリースノート

- `gemc` [{{ page.latest_tag }}][gemc-release] {{ page.latest_release_date }}{: .meta }
- `pygemc` [{{ page.latest_pytag }}][pygemc-release] {{ page.latest_prelease_date }}{: .meta }
- `clas12-systems` [{{ page.latest_ctag }}][clas12-release] {{ page.latest_crelease_date }}{: .meta }
- [`dev`]({{ page.release_notes }}/tag/{{ page.development_tag }}) {{ page.development_release_date }}{: .meta }


<br/><br/><br/>

# 付録

### ライセンス

[ライセンス条件](/home/license/)を参照してください。

<br/>


[gemc-release]: {{ page.release_notes }}/tag/{{ page.latest_tag }}
[pygemc-release]: {{ page.prelease_notes }}/tag/{{ page.latest_pytag }}
[clas12-release]: {{ page.crelease_notes }}/tag/{{ page.latest_ctag }}

<br/>

### 特定の機能を使用するための要件

[ストリーミング読み出し](/home/documentation/sro/plugins/)には、GEMC 0.5 の SRO インターフェースと、
同じ環境にインストールされた GEMC を使って再ビルドした実験用プラグインが必要です。FT-Cal の JLAB エンコーダは
`clas12-systems` に含まれています。`pygemc` をインストールするだけでは、ネイティブの SRO 実装は利用できません。

[頂点と角度に関するサンプル](/home/examples/basic/generator_manipulations)には、11 個のステアリングカードと
あらかじめ用意された Analyzer のプロットが含まれています。GEMC 0.5 以降を使用してください。GUI でのプロットには
Qt Charts が必要です。これらのサンプルのバッチシミュレーションと CSV の検証は、Qt Charts がなくても実行できます。

次のリリースでは、ビルド時に Qt Linguist ツールで GUI の翻訳カタログをコンパイルし、Qt の翻訳データで標準ダイアログを
ローカライズする予定です。以下のパッケージインストールコマンドには両方が含まれています。Homebrew 版の Qt には、これらのツールとカタログが
含まれています。GUI の表示言語は自動検出されますが、`-language=<code>` オプションで変更できます。


<br/>

## バイナリ版のインストールに必要なソフトウェア

<br/>

バイナリ版の tar アーカイブからインストールする場合に必要なのは、`gemc` の実行に必要なランタイムパッケージと、
アーカイブのダウンロードおよび展開に使用するツールのみです。ROOT は意図的にこの一覧から除外しています。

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

バイナリは Homebrew の Qt、SQLite、expat、zlib、TBB にリンクされています。可視化に使用する
X11/OpenGL ランタイムは XQuartz が提供します。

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

    - GEMC 0.5 以降には、C++20 に対応した C++ コンパイラと標準ライブラリが必要です。GCC 11 以降、Clang 13 以降、または
      Apple Clang 14 以降を使用してください。サポート対象のすべてのプラットフォームに、要件を満たすコンパイラが標準で付属しています。
    - [CMake](https://cmake.org) 3.16 以降
    - [Meson](https://mesonbuild.com) 1.10.1 以降

<br/>

- システムパッケージ（通常はシステムのパッケージマネージャでインストールします）:

    - expat: 2.0.1 以上
    - zlib: 1.2.3 以上
    - [Qt6](https://www.qt.io): 6.4.2 以上（GUI に必要）。SVG はツールバーのアイコンを提供し、Charts は
      GUI の Analyzer を有効にしますが、どちらのモジュールもオプションです。
    - [ROOT](https://root.cern): 6.36.04 以上（オプション。ROOT 形式での出力に必要）

<br/>

macOS および一部の主要な Linux ディストリビューションで、基本パッケージと依存パッケージを一括インストールするための
1 行のコマンドを以下に示します。

<br/>

{% capture tab1 %}

```shell
dnf install -y --allowerasing git make cmake gcc-c++ gdb valgrind libxcrypt-devel \
expat-devel zlib zlib-devel mariadb-devel sqlite-devel python3-devel ninja-build \
mesa-libGL-devel mesa-libGLU-devel libX11-devel libXpm-devel libXft-devel \
libXt-devel libXmu-devel libXrender-devel xorg-x11-server-Xvfb xrandr \
bzip2 wget curl nano bash zsh hostname gedit pv which \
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
bzip2 wget curl nano bash zsh hostname gedit pv which \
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
bzip2 wget curl nano bash zsh hostname gedit pv which \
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
bzip2 wget curl nano bash zsh hostname gedit pv which \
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
bzip2 wget curl nano bash zsh hostname gedit pv which \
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
brew install gnu-tar cmake mysql qt freeglut sqlite meson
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

### Geant4

**次のリリースで対応予定**

上記のシステムパッケージをインストールした後、追加で必要なのは
[Geant4](https://geant4.web.cern.ch) 11.3.2 以降のみです。`geant4-config` に %%PATH%% が通っている必要があります。
例えば、Geant4 を `$HOME/geant4/install` にインストールした場合は、次のコマンドを実行します。

```shell
export PATH="$HOME/geant4/install/bin:$PATH"
geant4-config --version
```

バージョン確認コマンドで既に目的の Geant4 のバージョンが表示される場合は、`export` の手順を省略できます。

<br/>

## サポート対象のテスト済みプラットフォーム

- macOS: 26 (Apple Silicon, `arm64`)
  {% for img in site.data.docker.images -%}
  {% if img.gemcv == "dev" %}
- {{ img.id }}: {{ img.osversion }}
  {% endif %}>
  {% endfor %}

<br/>
<br/>
<br/>
