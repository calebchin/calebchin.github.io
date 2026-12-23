---
title: "AVA: Agentic Variant Adjudication for Automated, Auditable Read-Level Review in Cancer Diagnostic Sequencing"
collection: publications
category: conferences
permalink: /publication/2026-11-05-ava-agentic-variant-adjudication
date: 2026-11-05
venue: 'Machine Learning for Health (ML4H) 2026, Findings Track'
paperurl: 'https://arxiv.org/abs/2611.14560'
codeurl: 'https://github.com/calebchin/AVA'
posterurl: '/files/ava_poster_24x36.pdf'
citation: 'Caleb Chin*, Sidharth Gupta*, Arun Kumaran Anguraj Vadivel*, Siddharth Arya, Arianna Zining He, Peter Zhukovsky, Cynthia Hawkins. (* equal contribution)'
---

Separating real tumor mutations from sequencing artifacts is central to cancer diagnostics, but fixed variant-allele-frequency and depth thresholds break down for borderline, low-VAF calls, leaving specialists to inspect read-level data by hand. AVA is an agentic framework whose subagents reason over the evidence, write investigative code, and return real-or-artifact adjudications with an auditable reasoning trace, with no training on existing data. On the SEQC2 DNA-seq benchmark and patient RNA-seq data, both closed-source and locally deployable open-weight models outperform the best achievable thresholds on borderline variants.

{% raw %}
```bibtex
@inproceedings{chin2026ava,
  title={{AVA}: Agentic Variant Adjudication for Automated, Auditable Read-Level Review in Cancer Diagnostic Sequencing},
  author={Caleb Chin and Sidharth Gupta and Arun Kumaran Anguraj Vadivel and Siddharth Arya and Arianna Zining He and Peter Zhukovsky and Cynthia Hawkins},
  booktitle={Machine Learning for Health 2026},
  year={2026},
  url={https://openreview.net/forum?id=uw1Ea86Qg1}
}
```
{% endraw %}
