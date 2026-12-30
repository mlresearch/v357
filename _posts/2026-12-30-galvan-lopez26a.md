---
title: Soft Symbol Grounding for Prototypical Concepts
openreview: P8lKmSTxOM
section: Main Track
abstract: 'Neuro-symbolic models are usually trained with supervision only on final
  labels, leaving the intermediate concepts unobserved. Since many concept assignments
  are consistent with a given label, training can predict labels correctly while recovering
  the wrong concepts, a failure known as a reasoning shortcut. Prototypical networks
  reduce shortcuts by anchoring each concept to a few labeled examples, but existing
  methods still couple perception and reasoning through a hand-crafted, task-specific
  differentiable loss that must be redesigned for every task. We introduce Soft-PNet,
  which removes this loss: it reframes concept grounding as a Metropolis walk over
  a precomputed cache of feasible symbolic solutions, guided by a prototype distribution
  built from a single labeled anchor per concept, and trains against one KL objective
  between the prototype-weighted cache and the network’s concept predictions. The
  objective is identical across tasks and remains applicable when the solution space
  cannot be enumerated. On MNIST-EvenOdd, Visual Sudoku, and Kand-Logic under scarce
  supervision, Soft-PNet matches loss-engineered prototypical networks at the concept
  and label levels and recovers concepts that soft-grounding baselines miss, with
  no loss engineering and lower training time.'
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: galvan-lopez26a
month: 0
tex_title: Soft Symbol Grounding for Prototypical Concepts
firstpage: 1
lastpage: 24
page: 1-24
order: 1
cycles: false
bibtex_author: Galv\'{a}n-L\'{o}pez, Marcos and Upreti, Nijesh and Aguilar-Ib\'{a}\~{n}ez,
  Carlos and Calvo, Hiram and Belle, Vaishak
author:
- given: Marcos
  family: Galván-López
- given: Nijesh
  family: Upreti
- given: Carlos
  family: Aguilar-Ibáñez
- given: Hiram
  family: Calvo
- given: Vaishak
  family: Belle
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
pdf: https://raw.githubusercontent.com/mlresearch/v357/main/assets/galvan-lopez26a/galvan-lopez26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
