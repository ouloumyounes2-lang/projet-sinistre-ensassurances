# Projet : Analyse des Sinistres Automobiles — ENSAssuRances

**ENSAR — A1 Data Science — 2025-2026**  
**Cours : Ingénierie des données — S. Manou-Abi**

## Description

Analyse de la base de données Contrats et Sinistres de la compagnie fictive ENSAssuRances. La base Contrats contient ~320 000 situations contractuelles (2019-2023, 40 variables) et la base Sinistres contient ~72 000 opérations de gestion (8 variables) sur ~35 000 sinistres uniques.

## Structure

```
├── README.md
├── notebooks/
│   ├── analyse_sinistres.Rmd         # Analyse R Markdown principale
│   └── dashboard_sinistres.Rmd       # Flexdashboard interactif
├── presentation/
│   └── presentation_sinistres.pptx   # Pitch 5 minutes
├── data/
│   ├── Contrat.csv                   # Table Contrats (~320 000 lignes)
│   └── Sinistre.xlsx                 # Table Sinistres (72 130 lignes)
├── docs/
├── figures/
└── .gitignore
```

## Contenu

**Volet 1 — Ingénierie** : group_by/summarise/filter/mutate, recodage (case_when, recode), jointures (pivot_longer + left/inner/right/full join), flux (if/else, switch, for, while, sapply/lapply/apply), dates (lubridate), valeurs manquantes, imputation KNN (VIM), données spatiales (code INSEE, carte choroplèthe avec sf)

**Volet 2 — Visualisation** : 12 graphiques ggplot2 (sinistres par année, segment, alimentation, âge, sexe, antécédents, petit rouleur, zones géographiques, véhicules à risque) + carte de France par département + analyse des montants de sinistres (mt_eval, mt_regl)

**Volet 3 — Analyse multivariée** : ACP (FactoMineR), AFC sur variables catégorielles (segment × alimentation, formule × classe d'âge, sexe × risque), clustering K-means + CAH (Ward), tests statistiques (Chi2, ANOVA, Kruskal-Wallis, Shapiro-Wilk, Spearman) avec formulation H0/H1 et interprétation des p-valeurs

**Dashboard** : flexdashboard avec indicateurs clés (taux de sinistralité, coût moyen, nb sinistres) et visualisations interactives

**Présentation** : pitch PowerPoint de 5 slides (données/pipeline, facteurs de risque, analyses multivariées, recommandations)

## Formules du cours intégrées

- Composantes principales ACP : $y_k = X_c u_k$
- Corrélation variable-composante : $\tilde{r}_{jk} = u_{jk} \sqrt{\lambda_k / s_{jj}}$
- Inertie intra-classe K-means : $W = \sum_{k=1}^{K} \sum_{i \in C_k} \|x_i - \mu_k\|^2$
- p-valeur : $p = P_{H_0}(|T| \geq |t_{obs}|)$
- Imputation KNN : $\hat{x}_{i,j} = \frac{\sum_{k \in N(i)} w_k x_{k,j}}{\sum_{k \in N(i)} w_k}$

## Bibliothèques R utilisées

dplyr, tidyr, ggplot2, readr, readxl, lubridate, stringr, corrplot, scales, forcats, FactoMineR, factoextra, cluster, class, sf, VIM, flexdashboard

## Auteur

Younes Ouloum — ENSAR A1 SD
