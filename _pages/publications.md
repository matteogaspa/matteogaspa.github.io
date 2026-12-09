---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

<style>
.publications-list {
  font-size: 0.9em;
  line-height: 1.5;
}

.publications-list p {
  margin-bottom: 1em;
}
</style>

{% if author.googlescholar %}
You can also find my articles on <u><a href="{{ author.googlescholar }}">my Google Scholar profile</a></u>.
{% endif %}

{% include base_path %}

## Preprints and Working Papers

<div class="publications-list" markdown="1">

Gasparin M. (202+). Jackknife+: new insights, extensions and merging. [[arXiv]](https://arxiv.org/abs/2612.13491)

</div>

## Published Papers

<div class="publications-list" markdown="1">

Gasparin M., Ramdas A. (202+). Merging uncertainty sets via majority vote, *Sankhya A*, accepted [[arXiv]](https://arxiv.org/abs/2401.09379)

Gasparin M., Goeman J.J., Heller R., Solari A. (2026). Combining dependent p-values:  Methods and properties from a practical perspective, *Annual Review of Statistics and Its Application*, in press [[link]](https://doi.org/10.1146/annurev-statistics-042925-093008)

Gasparin M., Ramdas A. (2026). Conformal online model aggregation. *Uncertainty in AI (UAI)*, Proceedings of the 42nd Conference on Uncertainty in Artificial Intelligence, PMLR 337:1663-1683, 2026. [[arXiv]](https://arxiv.org/abs/2403.15527) [[link]](https://proceedings.mlr.press/v337/gasparin26a.html)

Gasparin M., Ramdas A. (2025). Improving the statistical efficiency of cross-conformal prediction. *International Conference on Machine Learning (ICML)*, Proceedings of the 42nd International Conference on Machine Learning, PMLR 267:18848–18867. [[arXiv]](https://arxiv.org/abs/2503.01495) [[link]](https://proceedings.mlr.press/v267/)

Gasparin M., Wang R., Ramdas A. (2025). Combining exchangeable p-values. *Proceedings of the National Academy of Sciences (PNAS)*, 122(11), e2410849122. [[arXiv]](https://arxiv.org/abs/2404.03484) [[link]](https://doi.org/10.1073/pnas.2410849122)

Gasparin M., Scarpa B., Stanghellini E. (2025). Omitting continuous covariates in binary regression models: Implications for sensitivity and mediation analysis. *Statistica Neerlandica*, 79(1), e1236. [[arXiv]](https://arxiv.org/abs/2306.09969) [[link]](https://onlinelibrary.wiley.com/doi/full/10.1111/stan.12369)

Baritussio A., Giordani A.S., Basso C., Vicenzetto C., Lorenzoni G., Gasparin M., Iliceto S., Scarpa B., Gregori D., Marcolongo R., Caforio A.L.P. (2023). Uneventful COVID-19 infection and vaccination in a cohort of patients with prior myocarditis. *Vaccines*, 11(12), 1742. [[link]](https://www.mdpi.com/2076-393X/11/12/1742)

</div>

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
