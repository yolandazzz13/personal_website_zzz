---
title: Semantic Union Operator (LOTUS)
importance: 4
status: Course project · CSE 584, Advanced Database Management
dates: February–April 2025
image: /assets/img/sem-union.png
image_alt: "Semantic union workflow: concatenate tables, compare rows with a language model, and group duplicates."
collaborators: University of Michigan.
summary: >-
  Extending the LOTUS query engine with SEM_UNION operator, which designs an efficient three-level algorithm involving language models to enable record merging by semantic understanding.
# Add the public PDF at this path to enable the card link, or set a public PDF URL.
pdf: /assets/pdf/projects/CSE_584_Final_Report.pdf
pdf_label: Report
# Optional additional links, each with a label and a local path or public URL.
# See docs/PERSONALIZE.md for an example.
resources:
  - label: Slides
    url: /assets/pdf/projects/CSE584 Project Presentation.pdf
---

Merging database records is difficult when two records describe the same thing in different words. For this course project, I extended the LOTUS query engine with a semantic union operator that uses language models to recognize related records beyond exact text matches.

I designed a three-level matching algorithm, tuned prompts and cascade thresholds, and worked to reduce memory use and language-model calls. The project explored how to balance matching quality and computational cost.
