---
title: 'SoftReason: A Fully Differentiable Deductive Reasoning Architecture over High-Dimensional
  Perceptual Data'
openreview: qa17xgHFhw
section: Main Track
abstract: In many reasoning problems, the premises are not observed as discrete symbols,
  but must be inferred from high-dimensional inputs. Further, the predicate vocabulary,
  argument structure, and trusted evidence are supplied by a Knowledge Graph (KG),
  or rule definitions. Classical neuro-symbolic pipelines have a discrete interface
  between perception and deduction. We present a neuro-soft-symbolic architecture
  for differentiable deductive reasoning over latent perceptual facts and knowledge-provided
  predicates. SoftReason removes the gradient gap by representing the deductive state
  as a local soft interpretation tensor over candidate constants and predicates. Perception
  proposes probabilistic base facts, KG triples enter as high-confidence soft evidence,
  and every query anchor, predicate choice, and closure update remains differentiable.
  Our core innovation is a learned differentiable lift of the immediate-consequence
  operator. It uses predicate-definition embeddings and latent composition channels
  to form soft body-predicate mixtures, aggregate over all possible witnesses, propose
  query-conditioned head facts, and update the interpretation through a monotone probabilistic
  OR. We instantiate the framework on Knowledge-aware Visual Question Answering (KVQA),
  and demonstrates how SoftReason supports end-to-end perceptual grounding, KG evidence
  injection, and differentiable deductive closure in one trainable architecture.
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: abdalmageed26a
month: 0
tex_title: 'SoftReason: A Fully Differentiable Deductive Reasoning Architecture over
  High-Dimensional Perceptual Data'
firstpage: 1
lastpage: 15
page: 1-15
order: 1
cycles: false
bibtex_author: AbdAlmageed, Wael
author:
- given: Wael
  family: AbdAlmageed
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
pdf: https://raw.githubusercontent.com/mlresearch/v357/main/assets/abdalmageed26a/abdalmageed26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
