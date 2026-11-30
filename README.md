# code-aster-requirements

These are the [code_aster](https://code-aster.org) command files that Chaperone uses to check requirements against finite-element results.

Chaperone checks requirements on key performance indicators (KPIs) of a field-solver run, such as the maximum stress in a region, the tip deflection or the natural frequencies. It never imports or links code_aster. Each run has two parts:

- **The case's command file** (`*.comm`) defines the mesh `MAIL` and the result: `RESU` for a static or harmonic analysis, `MODES` for a modal one. It ends without `FIN`.
- **A generated fragment** (`kpi_tables.comm`) is appended to the command file, followed by `FIN()`. Chaperone's code_aster extractor writes the fragment from the KPI definitions. It turns what the KPIs need into tables (`CALC_CHAMP`, `CREA_TABLE`, `RECU_TABLE`) and writes them as JSON to logical unit 31. The export file returns that unit as `kpi_tables.json`.

Chaperone reads `kpi_tables.json` and the mesh, reduces the tables to KPI values, and records them with the solver image, the case and the extractor's hash as a KPI trace.

## Contents

| Path | What it is |
|---|---|
| `cantilever/cantilever.mail` | A 200 × 20 × 10 mm steel cantilever: 640 HEXA8 cells, turned into HEXA20 by `LINE_QUAD` in the command files. Units are mm, N, tonne and s. |
| `cantilever/static.comm` | The static case: a tip force `@F@` N in −z on a rigid tip face. |
| `cantilever/modal.comm` | The modal case: the lowest `@N@` modes (`CALC_MODES`). |
| `cantilever/harmonic.comm` | The harmonic case: a tip force of amplitude `@F@` N from 10 to 300 Hz (`DYNA_VIBRA`, hysteretic damping with a loss factor of 0.04). |
| `cantilever/generated/*.kpi_tables.comm` | The fragments Chaperone generated for these cases (root stress `SIGM_NOEU`, tip `DEPL`, the mode table, and the harmonic run's complex tip displacement through `POST_RELEVE_T`, because `CREA_TABLE` refuses complex fields). |
| `cantilever/generated/job.export` | The `run_aster` export file of a job. |

`@F@` and `@N@` are placeholders that Chaperone's sweep fills in for each point.

## Running a case

The cases run in the official container `simvia/code_aster:17.4.22`. With a case folder that holds `cantilever.mail`, a `job.comm` (the command file, then the fragment, then `FIN()`) and `job.export`:

```
docker run --rm -v <case folder>:/work -w /work simvia/code_aster:17.4.22 \
    bash -c "source /opt/activate.sh; run_aster job.export"
```

## Copyright

Copyright © 2026 Model Based Innovation LLC. All rights reserved.

code_aster is free software under the GNU GPL, © EDF. These files call its command language. They are not part of code_aster.
