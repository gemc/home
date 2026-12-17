---
layout: default
title: "安装"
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
lang: zh
human_reviewed: false
---

<!-- Upcoming with the next release -->

## GEMC 入门

如果你刚开始使用 GEMC，可以[在浏览器中试用 Notebook](/home/#try-gemc-in-your-browser)。
无需安装任何软件，即可修改配置并运行仿真。

在本地使用时，`gemc` 负责运行仿真，`pygemc` 则帮助你设计几何结构并分析结果。
大多数示例都会用到这两个组件。如果下载的是二进制发行版，请单独安装 Python 包。

| 目的                             | 从哪里开始                                                                  |
|---------------------------------|---------------------------------------------------------------------------|
| 在本机上运行仿真                  | [下载 GEMC](#download-a-precompiled-binary-distribution)                   |
| 设计几何结构或分析数据            | [安装 pygemc](#install-the-python-api)                                     |
| 在本地运行 Notebook              | [JupyterLab](#run-the-tutorials-in-jupyterlab)                            |
| 使用容器                         | [Docker](#run-in-a-docker-container) 或 [Apptainer](#run-using-apptainer) |
| 参与 GEMC 本身的开发              | [从源码构建](#build-from-source)                                           |


安装好这两个组件后，即可[运行你的第一次仿真](/home/documentation/quickstart/)。

<br/>

## 目录

- [安装 Python API](#install-the-python-api)
- [下载预编译的二进制发行版](#download-a-precompiled-binary-distribution)
- [从源码构建](#build-from-source)
- [在 JupyterLab 中运行教程](#run-the-tutorials-in-jupyterlab)
- [在 Docker 容器中运行](#run-in-a-docker-container)
- [使用 Apptainer 运行](#run-using-apptainer)
- [发行说明](#release-notes)与[许可证](#license)
- *附录*：
  - [安装二进制发行版所需的软件](#software-prerequisites-for-binary-installation)
  - [构建 GEMC 所需的软件与 Geant4
    安装](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
  - [受支持且经过测试的平台](#supported-and-tested-platforms)

<br/><br/>

## 安装 Python API

<br/>

`pygemc` 可从 [PyPI](https://pypi.org/project/pygemc/) 获取。
直接使用 `pip` 安装时，请在虚拟环境中使用 Python 3.10–3.14。在 macOS 上，请先运行
`brew install python@3.14`，然后在创建虚拟环境时使用 `python3.14`，而非不带版本号的 `python3`。

创建并激活虚拟环境：

```shell
python3 -m venv ~/venv/pygemc
source ~/venv/pygemc/bin/activate
python -m pip install pygemc
```

### 安装 PyVista

该 Python 包包含用于查看几何结构的 `pyvista`。要在 Jupyter 中导出 VTK 数据，请在同一环境中
安装可选的 Notebook 工具。

```shell
python -m pip install "pygemc[jupyter]"
```

可使用以下命令安装用于分析 ROOT 文件的可选依赖项：

```shell
python -m pip install "pygemc[root]"
```

### Python 版本与网格工具

在下一版本中，pygemc 将支持 Python 3.10–3.15（`>=3.10,<3.16`）。其 Meson 子项目将同时管理
GEMC 和 CLAS12 探测器系统各自的 Python 环境，从已安装的解释器中选择受支持的版本，
并在执行 `meson install` 时安装核心依赖项。网格修复和可靠的布尔运算预览
需要安装可选的 `mesh` 扩展依赖（`python -m pip install "pygemc[mesh]"`）。如果 pymeshlab 未提供
适用于你的 Python 版本或平台的发行包，请使用兼容的 Python 解释器安装此扩展依赖。若未安装，
布尔运算预览功能会发出警告，并改用可靠性较低的 VTK 备用方案。

<br/>

## 下载预编译的二进制发行版

二进制压缩包包含 `gemc` 可执行文件和示例（不含 `pygemc`）。Linux 版提供
`amd64` 和 `arm64` 两种架构的构建版本，macOS 版原生支持 Apple Silicon（`arm64`）。

解压之前，请务必查看[安装二进制发行版所需的软件](#software-prerequisites-for-binary-installation)。

首先选择安装目录：

```shell
gemc_home=/path/to/gemc
mkdir -p "$gemc_home"
cd "$gemc_home"
```

然后，执行与你的 Linux 发行版和 CPU 架构相匹配的选项卡中的命令。
这些命令将安装 GEMC 和 Geant4 data 文件。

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

macOS 安装包的文件名包含构建主机的 macOS 和 Clang 版本号，因此会随时间变化。
请先从 `{{ page.binary_tag }}` 发行版中获取确切的文件名，然后下载并解压：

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
安装完成后，使用 source 命令加载 GEMC 环境文件。如果希望每次启动 shell 时都能使用 GEMC，
请将以下命令添加到 `.bashrc` 或 `.zshrc` 中：

```shell
source /path/to/gemc/gemc.env
```

运行以下几项检查，验证安装是否成功：

```shell
gemc -v
test_gdynamic_plugin_load
test_gdata_event_verbose
```


<br/>



## 从源码构建

构建 GEMC 需要 Geant4。完整的要求列表请参见附录中的
[构建 GEMC 所需的软件与 Geant4
安装](#software-prerequisites-and-geant4-installation-for-the-gemc-build)
一节。

<br/>

### 1. 获取源码

下载代码：

{% capture tab1 %}
下载最新发行版：

```shell
git clone -c advice.detachedHead=false --branch {{ page.latest_tag }} {{ page.repo_link }}
cd src
```

{% endcapture %}

{% capture tab2 %}
克隆仓库以构建每夜更新的开发版：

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

### 2. 配置构建并安装 GEMC

GEMC 使用 [Meson](https://mesonbuild.com) 构建系统进行编译和安装。

**setup** 阶段会检查所需的依赖项并获取外部库。
这里使用 `build` 作为构建目录。

```shell
meson setup build --prefix=/path/to/install/gemc
```

**install** 阶段会构建并安装 GEMC。这里使用 `-q` 进行静默构建。

```shell
meson install -C build -q
```

安装完成后，还可以运行 `meson test -C build`，测试按当前配置构建的 GEMC。

<br/>

### 构建选项

- setup 选项 `-Droot=enabled` 可启用 ROOT 支持（需要系统已安装 ROOT）。
- setup 选项 `-Di_test=true` 可在测试中启用图形用户界面。
- 在构建或测试时使用 `-v` 可获得详细输出。
- 要删除构建目录并重新开始，请执行 `rm -rf build`，然后重新运行 setup。
- 使用 `-jN` 设置编译时的线程数。

<br/>

### 安装后设置

将以下内容添加到 shell 配置文件中（例如 `~/.bashrc` 或 `~/.zshrc`）：

```shell
export PATH=/path/to/install/gemc/bin:/path/to/install/gemc/python_env/bin:$PATH
```

PATH 中的第二个条目将随附的 Python 虚拟环境添加到搜索路径中，使 `python3`
指向该虚拟环境中的解释器，从而可以在脚本中使用
`import pygemc`。

使用以下命令检查已安装的仿真器和 Python 工具：

```shell
gemc -v
gemc-system-template --help
gemc-analyzer --help
```


<br/>

### 从源码构建 CLAS12 探测器系统

CLAS12 探测器系统
（[`clas12-systems`](https://github.com/gemc/clas12-systems)）0.3 版采用相同的 Meson 构建流程，不再
需要预先安装 GEMC。在仅安装了 Geant4 的环境中，例如
[`g4install`](https://github.com/gemc/g4install) Docker 镜像中，构建系统会自动从
`gemc` 子项目编译 GEMC，并将其安装到同一安装前缀下，因此可以从零开始安装
探测器几何结构和插件。只有 Geant4 必须预先安装，构建过程不会编译 Geant4。构建系统会优先
使用通过 `-Duse-gemc-location=<dir>` 显式指定的 GEMC，其次通过 `PATH` 或 pkg-config 查找已安装的 GEMC，
最后才从子项目源码构建 GEMC。

```shell
git clone --depth=1 --branch {{ page.latest_ctag }} https://github.com/gemc/clas12-systems
cd clas12-systems
meson setup build --prefix="$PWD/install"   # builds GEMC too if none is installed
meson compile -C build
meson install -C build
```

在下一版本中，使用已安装的 GEMC 构建 CLAS12 时，构建系统还将在 `python_env` 下安装或
更新 `pygemc` 及其命令行工具，使目录布局与单独安装 GEMC 时一致。


<br/><br/>

## 在 JupyterLab 中运行教程

<!-- Upcoming with the next release -->

要在本地或集群上运行 [GEMC 教程](/home/#try-gemc-in-your-browser)，可以选择 Docker 或
Apptainer。两者使用相同的预构建镜像。

```shell
# Docker
docker run --rm -p 8888:8888 ghcr.io/gemc/binder-tutorials:latest

# Apptainer
apptainer pull gemc-binder-tutorials.sif docker://ghcr.io/gemc/binder-tutorials:latest
apptainer exec gemc-binder-tutorials.sif jupyter lab --ip=0.0.0.0 --no-browser
```

<br/>

## 在 Docker 容器中运行

你可以使用 Docker 运行 GEMC。下表列出了可用的镜像。
这些镜像同时支持 `arm64` 和 `amd64`（Arch Linux 镜像仅支持 `amd64` [^1]）。

{:.zebra}

| 操作系统 | GEMC 版本 | 镜像仓库地址 | arm64 | amd64 |
|----|--------------|------------------|-------|-------|
{% for img in site.data.docker.images -%}
| {{ img.id }} {{ img.osversion }} | {{ img.gemcv }} | ```{{ img.tag }}``` | {{ img.arm64 }} | {{ img.amd64 }} |
{% endfor %}

上表列出的是 [Docker Hub](https://hub.docker.com/r/gemc/gemc) 上的镜像地址。这些镜像通过
[Docker 开源项目赞助计划](https://www.docker.com/community/open-source/application/)发布，该计划允许
不限次数地匿名拉取镜像。这些镜像同步自
[GitHub Container Registry](https://github.com/gemc/src/pkgs/container/src) 上的原始构建版本，
两个镜像仓库中的内容和标签完全相同。要改为从 GHCR 拉取镜像，请将 `docker.io/gemc/gemc:` 前缀替换为
`ghcr.io/gemc/src:` 并保留原标签，例如 `ghcr.io/gemc/src:dev-ubuntu-24.04`。

建议通过绑定挂载将工作成果保存在本地目录中。
以下命令以 `{{ site.data.docker.images[0].tag }}` 镜像为例，将容器路径 `{{ page.docker_remote_mount }}`
绑定到本地目录 `{{ page.docker_local_mount }}`。

[^1]: 在配备 Apple Silicon 的 Mac 上，如果要使用 `archlinux amd64` 镜像，请在 `docker run` 命令中添加
`--platform linux/amd64` 选项。

<br/>

### 批处理模式

```
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} {{ site.data.docker.images[0].tag }} bash
```

<br/>

### 浏览器图形界面

为方便启动交互式会话，请设置以下变量，并自行设置密码：

```shell
VPORTS=(-p 6080:6080 -p 5900:5900)
VNC_PASS=(-e X11VNC_PASSWORD=change-me)
VNC_BIND=(-e VNC_BIND=0.0.0.0)
GEO_FLAGS=(-e GEOMETRY=1920x1200)
```

```shell
docker run -it --rm -v {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} $VPORTS $VNC_BIND $VNC_PASS $GEO_FLAGS {{ site.data.docker.images[0].tag }}
```

然后在浏览器中打开 [`http://localhost:6080/vnc.html`](http://localhost:6080/vnc.html)，即可访问
图形界面。

<br/>



## 使用 Apptainer 运行

在 Linux 主机上，可以使用 `apptainer`（原名 `singularity`）运行 Docker 容器。
上面列出的 Docker 镜像也可用于 Apptainer。其运行方式与 Docker 类似，但需要显式使用 source 命令
加载入口脚本。

```
apptainer exec --cleanenv --bind {{ page.docker_local_mount }}:{{ page.docker_remote_mount}} docker://{{ site.data.docker.images[0].tag }} bash
```

然后执行：

```
source /usr/local/bin/docker-entrypoint.sh
gemc -v
```

<br/>

> [!WARNING]
> 通过远程主机连接时，Apptainer 中的图形界面（尤其是 OpenGL 窗口）可能无法
> 正常工作。


<br/>

<blockquote class="doc-important" markdown="1">
**注意**

Apptainer 使用默认缓存目录存储镜像。如果缓存目录已满，请将缓存目录和
临时目录设置在磁盘空间充足的位置。
例如，将 `sim_cache` 设置为一个空间充足的目录：

```shell
	export sif_cache=/path/to/$USER/cache
```

然后设置以下变量：

```shell
	export APPTAINER_CACHEDIR=$sif_cache/apptainer-cache
	export APPTAINER_TMPDIR=$sif_cache/apptainer-tmp
	export TMPDIR=$sif_cache/apptainer-tmp
```

再重新运行 apptainer。
</blockquote>


<br/><br/>

### 发行说明

- `gemc` [{{ page.latest_tag }}][gemc-release] {{ page.latest_release_date }}{: .meta }
- `pygemc` [{{ page.latest_pytag }}][pygemc-release] {{ page.latest_prelease_date }}{: .meta }
- `clas12-systems` [{{ page.latest_ctag }}][clas12-release] {{ page.latest_crelease_date }}{: .meta }
- [`dev`]({{ page.release_notes }}/tag/{{ page.development_tag }}) {{ page.development_release_date }}{: .meta }


<br/><br/><br/>

# 附录

### 许可证

参见[许可证条款](/home/license/)。

<br/>


[gemc-release]: {{ page.release_notes }}/tag/{{ page.latest_tag }}
[pygemc-release]: {{ page.prelease_notes }}/tag/{{ page.latest_pytag }}
[clas12-release]: {{ page.crelease_notes }}/tag/{{ page.latest_ctag }}

<br/>

### 特定功能的要求

[流式读出](/home/documentation/sro/plugins/)需要 GEMC 0.5 的 SRO 接口，实验插件也必须基于同一套
GEMC 安装重新构建。FT-Cal 的 JLAB 编码器
属于 `clas12-systems`，单独安装 `pygemc` 无法获得原生 SRO 实现。

[顶点与角度示例](/home/examples/basic/generator_manipulations)
包含 11 个仿真控制文件和预先准备好的 Analyzer 图表。请使用 GEMC 0.5 或更高版本。GUI 中的图表需要
Qt Charts。即使没有 Qt Charts，也可以运行这些示例的批处理仿真和 CSV 检查。

在下一版本中，Qt Linguist 工具将在构建期间编译 GUI 翻译文件，Qt 翻译数据将用于
标准对话框的本地化。下方的软件包安装命令涵盖这两项。Homebrew 提供的 Qt 也包含
这些工具和翻译文件。系统会自动检测 GUI 语言，也可以使用 `-language=<code>` 手动指定语言。


<br/>

## 安装二进制发行版所需的软件

<br/>

使用二进制压缩包安装时，只需安装 `gemc` 可执行文件所需的运行时软件包，以及用于下载和解压的工具。
此列表特意省略了 ROOT。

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

二进制文件链接到 Homebrew 提供的 Qt、SQLite、expat、zlib 和 TBB。XQuartz 提供
可视化功能所需的 X11/OpenGL 运行时环境。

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

## 构建 GEMC 所需的软件与 Geant4 安装

<br/>

- 构建工具与编译器：

    - GEMC 0.5 或更高版本需要支持 C++20 的 C++ 编译器和标准库，可使用 GCC 11+、Clang 13+ 或
      Apple Clang 14+。所有受支持的平台均自带符合要求的编译器
    - [CMake](https://cmake.org) 3.16 或更高版本
    - [Meson](https://mesonbuild.com) 1.10.1 或更高版本

<br/>

- 系统软件包（通常使用系统软件包管理器安装）：

    - expat：2.0.1 或更高版本
    - zlib：1.2.3 或更高版本
    - [Qt6](https://www.qt.io)：6.4.2 或更高版本（GUI 所需）。SVG 模块提供工具栏图标，Charts 模块
      用于启用 GUI 中的 Analyzer，这两个模块均为可选项
    - [ROOT](https://root.cern)：6.36.04 或更高版本（可选，输出 ROOT 格式时必需）

<br/>

以下单行命令可在 macOS 和一些常用的 Linux 发行版上安装基本软件包及其依赖项：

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

- 外部库，需使用与 GEMC 相同的 C++ 标准从源码编译（GEMC 0.5 或更高版本使用 C++20）：

    - [CLHEP](https://proj-clhep.web.cern.ch/proj-clhep/)：2.4.6.0 或更高版本
    - [Xerces-C](https://xerces.apache.org/xerces-c/)：3.2 或更高版本
    - [Geant4](https://geant4.web.cern.ch)：11.3.2 或更高版本

<br/>

> [!IMPORTANT]
> GEMC 支持以任意自定义方式安装的 `CLHEP`/`Xerces-C`/`Geant4`，不过
> **我们建议使用 [g4install](https://github.com/gemc/g4install) 仓库安装 Geant4**，
> 因为该仓库支持多个 Geant4 版本共存，并提供安装脚本。

<br/>

## 受支持且经过测试的平台

- macOS：26（Apple Silicon，`arm64`）
  {% for img in site.data.docker.images -%}
  {% if img.gemcv == "dev" %}
- {{ img.id }}: {{ img.osversion }}
  {% endif %}>
  {% endfor %}

<br/>
<br/>
<br/>
