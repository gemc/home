---
layout: default
title: 'GEMC option: runs_to_separate_files'
---

# `runs_to_separate_files`

Type: `switch`

Description: Write each conditions run to files with _run<run> before any thread suffix. Default: false; runs in this job append to the same output. Files are finalized at job shutdown. This applies to ordinary event/run outputs; SRO filenames are implementation-defined.

Generated from:

```sh
gemc help runs_to_separate_files
```

```text
-runs_to_separate_files: Write each conditions run to files with _run<run> before any thread suffix. Default: false; runs in this job append to the same output. Files are finalized at job shutdown. This applies to ordinary event/run outputs; SRO filenames are implementation-defined.

   •Default value is off
```
