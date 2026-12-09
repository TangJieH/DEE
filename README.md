# Beyond Temporal Coverage

**Evaluating and Compacting Temporal Evidence for Long-Video Question Answering**

Jiehui Tang · Yunlong Yu · Jungong Han · Zhongfei Zhang

[![Project Page](https://img.shields.io/badge/Project-Page-brightgreen)](https://tangjieh.github.io/DEE/) &nbsp; <img alt="Paper — Coming Soon" src="https://img.shields.io/badge/Paper-Coming%20Soon-lightgrey">

[![Overview of the DEE evaluation protocol and source-contained evidence compaction](assets/images/method-overview.png)](https://tangjieh.github.io/DEE/)

## Overview

A temporal span can cover a decisive clue while the sampled frames miss it. **Decision-Evidence Efficiency (DEE)** compares the evidence submitted by different systems under a shared observation budget and a frozen Reader. It measures answer recoverability, retained temporal duration, and the effect of local frame removal.

**Source-Contained Evidence Compaction** reorganizes each system’s submission. DAC assigns a question-specific retention budget. VOCC uses verified observations to find shorter temporal supports that reproduce the target input under the same sampler.

The evaluation covers **15 upstream systems**, **7,413 questions**, and **770 CG-Bench videos**.

## Resources

Paper, code, and benchmark data are forthcoming. The project figures are in [assets/images](assets/images).
