# Projet : Analyse des Sinistres Automobiles — ENSAssuRances

**ENSAR — A1 Data Science — 2025-2026**  
**Cours : Ingenierie des donnees — S. Manou-Abi**

## Description

Analyse de la base de donnees Contrats et Sinistres de la compagnie fictive ENSAssuRances. La base Contrats contient ~320 000 situations contractuelles (2019-2023, 40 variables) et la base Sinistres contient ~72 000 operations de gestion (8 variables) sur ~35 000 sinistres uniques.

## Structure

```
├── README.md
├── notebooks/
│   ├── analyse_sinistres.Rmd         # Analyse R Markdown principale
│   └── dashboard_sinistres.Rmd       # Flexdashboard
├── data/
│   ├── Contrat.csv                   # Table Contrats (~320 000 lignes)
│   └── Sinistre.xlsx                 # Table Sinistres (72 130 lignes)
├── docs/
├── figures/
└── .gitignore
```

## Contenu

**Volet 1 — Ingenierie** : group_by/summarise/filter/mutate, recodage (case_when, recode), jointures (pivot_longer + left/inner/right/full join), flux (if/else, switch, for, while, sapply/lapply/apply), dates (lubridate), valeurs manquantes, donnees spatiales (code INSEE)

**Volet 2 — Visualisation** : 12 graphiques ggplot2 (sinistres par annee, segment, alimentation, age, sexe, antecedents, petit rouleur, zones geographiques, vehicules a risque)

**Volet 3 — Analyse multivariee** : ACP (FactoMineR), clustering K-means + CAH, tests statistiques (Chi2, ANOVA, Kruskal-Wallis, Shapiro-Wilk, Spearman)

**Dashboard** : flexdashboard avec indicateurs cles et visualisations interactives

## Auteur

Younes Ouloum — ENSAR A1 SD
