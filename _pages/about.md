---
permalink: /
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---


I work as a Research Scientist at [Meta](https://meta.com). I currently work on invisible watermarking for images and video. My research interests are Invisible Watermarking, Object Detection, OCR, Deep Learning, Graph Neural Networks, Explainable AI, and High-Performance Computing.

## Education 🎓
- Ph.D. in Intelligent Systems Eng. (Computer Eng. Major), Indiana University, June 2025
- M.S. in Computer Eng., Pamukkale University, 2016
- B.S. in Computer Eng., Pamukkale University, 2013


## Recent News
- [09/2026] Our paper [The Text on the Creative: An Under-Exploited Ranking Modality for Short-Form Video Ads](https://doi.org/10.1145/3773078.3831887) was published at ACM RecSys 2026.
- [06/2026] Our paper [Explainable Graph Sparsification with Shapley Values](https://doi.org/10.1145/3774904.3792909) was published at the ACM Web Conference 2026 (WWW26).
- [04/2026] Our paper [Scalable GNN Explanations with Distributed Shapley Values](https://doi.org/10.14778/3811243.3811247) was published in PVLDB, Vol. 19.
- [06/2025] I joined Meta as a Research Scientist.
- [04/2025] I successfully defended my PhD.
- [03/2024] I was awarded the NSF Student Travel Grant to attend the ACM Web Conference 2024 (WWW24).
- [01/2024] Our work "[GNNShap: Scalable and Accurate GNN Explanation using Shapley Values](https://arxiv.org/ftp/arxiv/papers/2401/2401.04829.pdf)" has been accepted as a conference paper at the ACM Web Conference 2024 (Acceptance rate 20.02%).

## Selected Publications
{% assign selected = site.publications | where: "selected", true | reverse %}
<ul>
{% for post in selected %}
  <li><a href="{{ post.url }}">{{ post.title }}</a>
  {% include publication-citation.html citation=post.citation %}</li>
{% endfor %}
</ul>

[All publications](/publications/)
