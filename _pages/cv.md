---
layout: clarity-post
title: "CV"
permalink: /cv/
redirect_from:
  - /resume
---

{% include base_path %}

[Download PDF]({{ base_path }}/files/Chin_Caleb_CV_2026-12-23.pdf) *(Last updated December 2026)*

Education
======
* M.S. in Applied Computing, AI in Healthcare Concentration, University of Toronto, August 2025 – Expected December 2026
  * GPA: 4.0/4.0
* B.A. in Computer Science, Cornell University, August 2021 – May 2025
  * GPA: 4.19/4.3
  * Merrill Presidential Scholar (top 1% of class)

Experience
======
* May 2026 – Present: AI Research Intern
  * Centre for Addiction and Mental Health, Toronto, ON, Canada
  * Built Python package for verbatim speech-to-text transcription, diarization, and NER + LLM-based de-identification of clinical interviews, processing 650+ hours of audio and reducing 3-5 months of manual work to 16 hours
  * Developed LLM inference pipeline on local compute, serving open-weight models with vLLM batch inference to generate structured predictions of depression diagnosis, severity, and treatment response for 500+ clinical trial participants
  * Designed context attribution method for measuring qualitative feature importance and determining self-consistency and reliability in LLM clinical reasoning for psychiatry

* June 2024 – August 2025: Undergraduate Research Intern
  * Cornell Tech, New York, NY
  * Co-first authored open source Python package and peer-reviewed workshop paper for nearest neighbor matrix completion presented at the CODEML workshop at ICML 2025
  * Implemented and validated a novel distributional matrix completion method for robustness to mean drift in counterfactual inference for clinical trial panel data
  * Designed and implemented AutoNN, a new nearest neighbor matrix completion method for automatic interpolation between debiasing and denoising

* May – August 2022 & 2023: Data Analytics Intern
  * Tufts Medicine, Boston, MA
  * Built workforce planning, OR efficiency, and patient delay dashboards to address lack of real-time operational visibility, now deployed organization-wide to support data-driven decision-making
  * Automated unstructured manual data processing workflows by creating ETL pipelines in Python and Excel VBA
  * Used statistical analyses to analyze recruitment data and present to executive leadership, directly informing policy updates for the organization's fair hiring initiatives

* September 2018 – May 2025: Computer Science Teaching Assistant
  * Cornell University (Ithaca, NY) and Middlesex Community College (Lowell, MA)
  * Led office hours with 20+ students on topics ranging from programming basics to probability theory
  * Mentored 10+ new TAs and led TA training activities across disciplines
  * Awarded Massachusetts NEASEA Student Employee of the Year and CS Course Staff Exceptional Service Award

Research and Projects
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

* [otus: Speech-to-text for clinical interviews with automated de-identification pass]({{ base_path }}/portfolio/otus/), May 2026 – Present
  * Python package for locally deployed transcription and automatic de-identification for sensitive clinical interviews

Skills
======
* Programming Languages: Python, R, Java
* Frameworks & Libraries: PyTorch, vLLM, NumPy, Pandas, scikit-learn, matplotlib
* AI/ML: local LLM inference & evaluation, clinical predictive modeling and experimental design, locally-deployed agents
* Tools: Google Cloud Platform, Git/GitHub, LaTeX, PowerBI

{% comment %}
Hidden for now: not on the resume. Move back above the comment to show again.

Education extras (Cornell): Information Science major, Minor in Public Policy, Degree Marshall
  * Relevant coursework: Deep Learning, Reinforcement Learning, Natural Language Processing, Computer Vision
{% endcomment %}
