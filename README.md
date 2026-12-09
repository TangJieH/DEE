# Beyond Temporal Coverage

**Evaluating and Compacting Temporal Evidence for Long-Video Question Answering**

Jiehui Tang · Yunlong Yu · Jungong Han · Zhongfei Zhang

[Project page](https://tangjieh.github.io/DEE/) · [Method details](https://tangjieh.github.io/DEE/#compaction)

![Overview of the DEE evaluation protocol and source-contained evidence compaction](method-overview.png)

## Overview

How much of a long video does a system need to support a correct answer? We evaluate the temporal evidence submitted by different systems under a shared observation budget and a frozen Reader. **Decision-Evidence Efficiency (DEE)** measures answer recoverability, native temporal duration, and the response to removing local groups of observed frames.

**Source-Contained Evidence Compaction** reorganizes the submitted evidence. DAC assigns a question-specific retention budget without per-question answer verification. VOCC uses verified observations as reconstruction targets, seeking shorter temporal supports that reproduce those observations under the same sampler.

The evaluation covers **15 upstream systems**, **7,413 questions**, and **770 CG-Bench videos**.

## Release status

This repository hosts the project overview. Paper, code, and benchmark resources will be linked here when available.
