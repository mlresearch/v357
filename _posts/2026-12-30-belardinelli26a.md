---
title: 'ClosureBench: A Benchmark for Reasoning under Closure Assumptions'
openreview: TEaW3pdZOZ
section: Main Track
abstract: AI agents built on large language models (LLMs) often answer questions from
  incomplete records. Missing information might be interpreted as ’unknown’ or ’false’
  depending on the completeness of the source. Current evaluations fail to distinguish
  these two aspects since they are usually interwoven with other reasoning demands.
  We present ClosureBench, a benchmark that tests whether LLMs follow the stated rules
  for dealing with missing information. Every base scenario is tested under OWA, CWA,
  and LCWA, and only the treatment of missing information changes between variants.
  ClosureBench provides a verified base benchmark as well as agent extensions for
  action choice, source scope, and updates. A model is considered correct on a base
  scenario only if it provides correct answers in all of its closure variants. Across
  960 instances, overall accuracy can mask substantial closure mistakes. Models achieve
  overall accuracy from 71.18% to 99.86% across replicated runs, but their core switch
  accuracy, measured on the scenarios whose gold label actually changes with the contract,
  varies between 18.23% and 99.31%. Large discrepancies emerge under LCWA. For example,
  some agents choose ’unknown’ despite the prompt indicating that missing information
  should be treated as ’false’. Our findings demonstrate that evaluations of AI agents
  should not only measure whether agents can reason over existing facts, but also
  whether they use the appropriate assumption when information is absent.
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: belardinelli26a
month: 0
tex_title: 'ClosureBench: A Benchmark for Reasoning under Closure Assumptions'
firstpage: 1
lastpage: 17
page: 1-17
order: 1
cycles: false
bibtex_author: Belardinelli, Francesco and Corradini, Flavio and Leonesi, Matteo
author:
- given: Francesco
  family: Belardinelli
- given: Flavio
  family: Corradini
- given: Matteo
  family: Leonesi
date: 2026-12-30
address:
container-title: Proceedings of the 20th Conference on Neurosymbolic Learning and
  Reasoning
volume: '357'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 30
pdf: https://raw.githubusercontent.com/mlresearch/v357/main/assets/belardinelli26a/belardinelli26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
