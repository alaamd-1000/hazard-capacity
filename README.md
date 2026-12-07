# Do five capacity indicators measure one thing?

A hazard and capacity project on 186 countries

I wanted to compare disaster hazard with the capacity of a country to cope. I built one capacity score from five common indicators, then asked two questions: do these five really measure one thing, and what does a single score hide?

This is a student project. I am doing an M.A. in social planning at Assiut University. The index is preliminary and I have not tested it against real disaster outcomes.

## Data

•⁠  ⁠*Hazard:* INFORM Risk, Mid-2026 release, hazard and exposure side only. 9 components (7 natural, 2 conflict) for 191 countries. INFORM is published under CC BY 4.0.
•⁠  ⁠*Capacity:* five indicators, each rescaled 0 to 10, higher is more capacity: government effectiveness and control of corruption (World Bank WGI), physicians per 1,000 (World Bank), government health spending as a share of total government spending (World Bank), social protection coverage, SDG 1.3.1 (ILO).

186 countries have enough data for the final panel.

## Method

Latest value from 2019 on. Extreme values cut at the 5th and 95th percentile, then rescaled 0 to 10. Physicians per 1,000 is logged first because the distribution is skewed. The indicators are grouped into three equal pillars: governance, social protection, health. A country needs at least four of the five. No missing values are filled in. The gap is the percentile rank of hazard minus the percentile rank of capacity. It is a percentile difference, not a final index.

## What I found

•⁠  ⁠A plain average of the five gives almost the same ranking as the three pillars (Spearman 0.994).
•⁠  ⁠Hazard and capacity move in opposite directions (Spearman -0.477). My capacity score and INFORM's own risk score also move in opposite directions (-0.774).

![World map of the hazard versus capacity gap for 186 countries. Red marks high hazard with low capacity, blue the reverse, grey no data. Small states are too small to see.](PHOTO-2026-12-07-06-02-36.jpg)

•⁠  ⁠*The weights matter, mostly for one indicator.* Varying the weights (Sobol total-order index), social protection comes out at about 0.70. Physicians next at about 0.2. The other three are between 0.07 and 0.16 and their order changes between runs. About 70 percent of the ranking variation comes from how much weight one indicator gets.
•⁠  ⁠*A Bayesian model gives a probability, not only a rank.* Capacity is treated as a hidden score measured with noise by the five indicators. The chance of being in the worst tenth of the gap is about 1.00 for Myanmar, Somalia, DR Congo, Sudan and Yemen. Then 0.999 Haiti, 0.998 Afghanistan, 0.997 South Sudan, 0.996 Mali. Further down Venezuela 0.985, Nigeria 0.935, Central African Republic 0.912, Pakistan 0.897.

![World map of the probability that each country is in the worst tenth of the gap.](PHOTO-2026-12-07-06-02-37.jpg)

•⁠  ⁠*Capacity is close to one dimension.* The first component of the correlation matrix carries 72.8 percent of the variance and is the only one with an eigenvalue above 1 (3.64). A similarity network of the 186 countries, each linked to its 5 most similar, looks like one long gradient. Louvain still finds 9 communities (modularity 0.703).

![Similarity network of 186 countries, coloured by nine communities.](PHOTO-2026-12-07-06-02-38.jpg)

•⁠  ⁠*Countries at the same level can fail in different places.* Community 6 (Brazil, China, Russia) matches community 4 (Germany, Japan) on social protection, 8.2 against 8.3, but its governance is 5.0 against 8.3. The Gulf states in community 7 have physicians at 7.6 but social protection at only 3.2.

![Mean score on each of the five indicators for the nine communities, 0 to 10.](PHOTO-2026-12-07-06-02-39.jpg)

## The indicator that does not fit
Government health spending is the odd one out. Four checks point the same way: its noise in the Bayesian model is the largest (0.813, governance 0.293), it is the hardest to predict from the other four (held-out R-squared 0.427, governance 0.728), it has the lowest loading on the first component (0.766, governance 0.919), and in the community profiles it often moves against the others.

So it carries the least shared signal, but the composite counts it the same. One score is fair as a single dimension, but it leaves out about 27 percent of the variance, and much of that sits in this one indicator.

## Limits

•⁠  ⁠Health spending is a share of the government budget, not of GDP. A country with heavy debt payments can look as if it ignores health.
•⁠  ⁠The indicators come from different years and different agencies.
•⁠  ⁠INFORM hazard and the capacity indicators are not fully independent. I did not test how much they overlap.
•⁠  ⁠I also tried a Bayesian model with free loadings. It did not converge, so I left it out.
•⁠  ⁠Small states do not show on the map. The ranked table has them.
•⁠  ⁠The Sobol numbers move a little between runs, so I report them as rough values.
•⁠  ⁠A stronger test needs country-level mortality or displacement data. I did not have it.

## Code

The notebook ⁠ hazard_capacitylean.ipynb ⁠ runs top to bottom in nine sections. Packages: pandas, numpy, scipy, geopandas, matplotlib, plotly, SALib, pymc, arviz, networkx, openpyxl.

Source: INFORM. 2026. INFORM Risk Index midterm 2026. https://drmkc.jrc.ec.europa.eu/inform-index
Data: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/
