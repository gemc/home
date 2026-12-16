---
layout: default
title: Output
order: 50
description: Overview of GEMC output formats and how to configure gstreamer outputs
permalink: /documentation/output/
---

# Output

Choose a format that works with the tools you use to analyze data. For example, choose CSV to inspect
values in a spreadsheet or ROOT to work with trees. You can save both in the same run.

List the formats and file names under %%gstreamer%% in your YAML file. Each output plugin writes the
event, run or frame data in its own format.

```yaml
gstreamer:
  - format: csv
    filename: myrun
  - format: root
    filename: myrun
```

Multiple entries are allowed; GEMC instantiates all configured plugins in parallel.

<br/>

## Built-in formats

| Format | Type token | Extension | Best for |
|--------|-----------|-----------|----------|
| [ASCII](/home/documentation/output/ascii) | `ascii` | `.txt` | Inspection, debugging |
| [CSV](/home/documentation/output/csv) | `csv` | `.csv` | Python / pandas analysis |
| [JSON](/home/documentation/output/json) | `json` | `.json` | Web tools, streaming pipelines |
| [ROOT](/home/documentation/output/root) | `root` | `.root` | HEP analysis with ROOT TTrees |
| [HIPO](/home/documentation/output/hipo) | `hipo` | `.hipo` | CLAS12 analysis with standard banks |

HIPO is a separately installed plugin specific to the CLAS12 detector suite. The remaining
formats are bundled with GEMC.

<br/>

## Output types

The `type` sub-key selects what the plugin writes:

| Type | Content |
|------|---------|
| `event` (default) | per-event hits: headers, true info, digitized data, generated particles |
| `stream` | per-frame time-snapshot payloads |

```yaml
gstreamer:
  - format: root
    filename: myrun
    type: event       # default
  - format: csv
    filename: myrun
```

<br/>

## Threading and file naming

Event-based outputs (such as `flux` or custom plugins) produce **one file per worker thread**.
The thread index is appended to the filename automatically:

```
myrun_t0.root   myrun_t1.root   myrun_t2.root   ...
```

Run-based outputs (such as `dosimeter`) accumulate across the full run and produce a
**single file per streamer**:

```
myrun.root
```

**Upcoming with the next release:** when one job processes several conditions runs, all runs are retained
in the shared output instead of overwriting earlier ones. Set
[`runs_to_separate_files`](/home/documentation/api/options/runs_to_separate_files) to write each run to
its own file, named with a `_run<run>` infix before the thread suffix (for example `myrun_run18305_t0.root`).

The number of threads is controlled by `nthreads`. A value of `0` (the default) uses one thread
per available core.

<br/>

## Event buffer

Each streamer instance accumulates events in memory and flushes them to disk in batches.
The default batch size is 100 events. Adjust it with `ebuffer`:

```yaml
ebuffer: 50
```

Smaller values reduce peak memory use at the cost of more frequent I/O.

<br/>

## Writing a custom plugin

When the built-in formats are not enough, you can ship your own output plugin as a `.gplugin`
shared library. See [Writing an output plugin](/home/documentation/output/gplugin) for a
step-by-step guide.
