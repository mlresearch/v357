---
title: 'From Natural Language to Exact Cover: A Neuro-Symbolic Approach to Zebra Puzzles'
openreview: SeojJTHKU0
section: Main Track
abstract: Chain-of-Thought (CoT) generation has substantially improved the performance
  of Large Language Models (LLMs) on complex reasoning tasks, including code generation,
  data analysis, and exam-style question answering. Despite these advances, purely
  neural LLMs continue to struggle with elementary logical reasoning problems and
  lack the determinism, soundness, and reliability characteristic of symbolic reasoning
  systems. Conversely, classical symbolic methods such as SAT solving and exact cover
  guarantee correctness and completeness, but require problems to be expressed in
  highly specialized formal encodings, limiting their applicability to natural language
  inputs. In this work, we present a synergistic neuro-symbolic framework that bridges
  this gap by combining neural semantic parsing with deterministic exact cover reasoning.
  Given a Zebra-style logic puzzle in natural language, an LLM translates entities
  and constraints into structured tool calls that construct an exact cover instance.
  A symbolic solver then computes the solution and provides feedback to iteratively
  refine invalid, under- or overconstrained encodings, exploiting the uniqueness property
  of Zebra puzzles. We conduct a comprehensive empirical evaluation across multiple
  parameter scales, post-training paradigms, and LLM families. The results demonstrate
  that our hybrid approach consistently outperforms strong plain neural baselines,
  including CoT prompting, as well as recent neuro-symbolic methods.
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: skaisgiris26a
month: 0
tex_title: 'From Natural Language to Exact Cover: A Neuro-Symbolic Approach to Zebra
  Puzzles'
firstpage: 1
lastpage: 32
page: 1-32
order: 1
cycles: false
bibtex_author: Skaisgiris, Paulius and Pammer, Thomas and Semmelrock, Veronika and
  Ielanskyi, Mykyta and Heisinger, Maximilian and Kobler, Erich
author:
- given: Paulius
  family: Skaisgiris
- given: Thomas
  family: Pammer
- given: Veronika
  family: Semmelrock
- given: Mykyta
  family: Ielanskyi
- given: Maximilian
  family: Heisinger
- given: Erich
  family: Kobler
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
pdf: https://raw.githubusercontent.com/mlresearch/v357/main/assets/skaisgiris26a/skaisgiris26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
