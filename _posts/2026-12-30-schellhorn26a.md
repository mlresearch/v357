---
title: 'NeSyCat Torch: A Differentiable Tensor Implementation of Neuro Symbolic Categories'
openreview: J2TXJmmEQQ
section: Main Track
abstract: 'Neurosymbolic semantics is fragmented: classical, fuzzy, probabilistic
  and neural systems each define truth by their own inductive rules. NeSyCat, extending
  ULLER, subsumes them under a single inductive definition of truth, parametric in
  a strong monad and an aggregation structure on truth-values. What it lacked was
  an account of predicates and functions learned by neural networks. \nesycattorch
  supplies it, interpreting computational symbols by neural networks in probabilistic-programming
  and tensor backends. The distribution monad gives the reference semantics, the lazy
  log-tensor monad over the log-semiring gives numerically stable differentiable training,
  and a batch monad handles mini-batches. The axioms are the source code: written
  once in monad-based \doNotation, bind performs marginalisation and prunes unneeded
  branches lazily. On MNIST addition our implementations outperform LTN and DeepProbLog
  in speed and accuracy, while DeepStochLog and A-NeSI stay slightly more accurate.
  We aim not at top accuracy but at generality: one monad-parametric framework supporting
  classical, fuzzy and probabilistic first-order semantics at competitive accuracy
  and speed. Instantiating it with the Giry monad would extend it to continuous probability,
  though a neural representation for that is left to future work. All theorems are
  machine-checked in Lean.'
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: schellhorn26a
month: 0
tex_title: 'NeSyCat Torch: A Differentiable Tensor Implementation of Neuro Symbolic
  Categories'
firstpage: 1
lastpage: 16
page: 1-16
order: 1
cycles: false
bibtex_author: Schellhorn, Daniel Romero and Mossakowski, Till and Gehrke, Bj\"{o}rn
author:
- given: Daniel Romero
  family: Schellhorn
- given: Till
  family: Mossakowski
- given: Björn
  family: Gehrke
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
pdf: https://raw.githubusercontent.com/mlresearch/v357/main/assets/schellhorn26a/schellhorn26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
