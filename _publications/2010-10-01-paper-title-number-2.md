---
title: "Green TTA: Benchmarking the Energy Consumption of Test-Time Adaptation"
collection: publications
category: preprints
permalink: /publication/green-tta
excerpt: 'Test-time adaptation (TTA) mitigates performance loss under distribution shift by updating models on unlabeled data during inference. Since the adaptation update is computed on every input, TTA's energy cost quickly accumulates, yet remains largely unmeasured. While efficiency is generally measured via latency, we argue that energy is a key additional metric: it is universally comparable across hardware and directly convertible to carbon emissions and the financial cost of deployment. We present, to our knowledge, the first systematic GPU energy benchmark of TTA, covering eight methods and six architectures on ImageNet-C. We find that ETA/EATA (2022) and Tent (2021) are optimal along the energy-accuracy Pareto frontiers, beating more recent methods. Component-level energy breakdowns show that forward and backward passes account for the majority of per-batch energy, but gradient-free methods such as FOA incur extra energy costs. Our benchmark highlights room for improvement in energy-efficient TTA. We also introduce an energy-bounded evaluation where a fixed energy budget determines how often a method can adapt, which can change the ranking of TTA methods. By shedding light on TTA's energy costs, we aim to inspire efficient adaptation strategies without sacrificing accuracy. Our open-source benchmark code is included at \href{https://github.com/vivianwhite/green-tta}{https://github.com/vivianwhite/green-tta}.'
date: 2026-12-30
venue: ''
slidesurl: ''
paperurl: 'http://vivianwhite.github.io/files/green-tta-preprint.pdf'
citation: 'Vivian White, Michika Hiratsuka, and Evan Shelhamer. (2026). &quot;Green TTA: Benchmarking the Energy Consumption of Test-Time Adaptation.&quot; <i>Preprint</i>.'
---
