# GRUS

**Sandhill Crane bioacoustics on the Platte River.**

GRUS is an end-to-end bioacoustic research pipeline built around the spring Sandhill Crane migration through central Nebraska: field recording at roost sites, vocalization annotation (onsets and offsets, call types, liftoff events), feature extraction, and statistical analysis across a multi-million-frame audio corpus. The work is grounded in annotated field sessions at Rowe Sanctuary and in fifteen-plus years of watching this migration in person.

## What the instrument does

- Ingests long-duration field recordings and normalizes them into an analysis-ready corpus
- Supports human-in-the-loop annotation of call events, with every label tied to a documented collection protocol
- Extracts acoustic features at scale and runs sequence-structure and collective-behavior analyses over the annotated corpus
- Ships with the same discipline as every Anima Audire pipeline: documentation first, no silent failures, claims audited before belief

## Why this repo is quiet

The pipeline and its findings are part of active research, with manuscripts in preparation. Results are held for peer review, so neither the analysis code nor any findings are published here yet. Code, selection tables, and documentation will land in this repo as the work clears publication.

In the meantime, a small public demo of the basic annotation workflow, run on an openly licensed recording, lives in [crane-annotation-demo](https://github.com/RobotWhiteBread/crane-annotation-demo).

## Stack

`Python` · `librosa` · `Raven / Raven Lite` · `pandas` · `PyTorch` · `Postgres/Parquet` · `Docker` · `AWS`

---

Anima Audire, LLC · [Profile](https://github.com/RobotWhiteBread)
