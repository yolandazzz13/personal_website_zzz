---
title: Latent Hazard Uncertainty Quantification
importance: 1
status: Ongoing research · Manuscript in preparation
dates: May 2026–present
image: /assets/img/latent_hazard/thumbnail.png
image_alt: "Latent hazard uncertainty with an imperfect model and a better model, showing tighter uncertainty with the better model."
collaborators: >-
  With Minxing Zheng and [Shixiang (Woody) Zhu](https://www.andrew.cmu.edu/user/shixianz/index.html), Carnegie Mellon University.
summary: >-
  A conformal method for uncertainty quantification on latent hazard of a system with coverage guarantee under an imperfect predictive model
# Add the public PDF at this path to enable the card link, or set a public PDF URL.
pdf: /assets/pdf/projects/Latent_Hazard_under_model_Misspecification.pdf
# Optional additional links, each with a label and a local path or public URL.
# See docs/PERSONALIZE.md for an example.
resources: []
---

The failure hazard of a generating unit cannot be observed directly, and the models engineers use to estimate it can be imperfect. I develop uncertainty sets for this hidden hazard using observed outage times, so that maintenance decisions can account for uncertainty in the model.

My contribution combines conformal inference with a survival model to identify compatible hazards. I also replaced a search over many model coefficients with a bounded, one-dimensional search and study how model error affects the width of the uncertainty sets using synthetic and hydropower data.
