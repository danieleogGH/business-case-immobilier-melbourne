# Business Case Immobilier — Analyse du marché de Melbourne

Analyse exploratoire du marché immobilier de Melbourne, réalisée dans le cadre d'un business case : une agence immobilière fictive veut arrêter de fixer ses prix "au doigt mouillé" et cherche à identifier objectivement les variables qui valorisent ou dévaluent un bien.

## Contexte

- **Dataset** : [Melbourne Housing Snapshot (Kaggle)](https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot)
- **Contrainte** : analyse à réaliser en temps limité (format business case), avec un focus sur la compréhension métier et la recherche de corrélations plutôt que sur le nettoyage exhaustif des données.
- **Objectif** : identifier les variables qui expliquent le prix d'un bien, et en tirer des recommandations concrètes pour les vendeurs.

## Ce que contient l'analyse

- Vue d'ensemble du dataset (valeurs manquantes, distribution des prix, valeurs aberrantes)
- Matrice de corrélation entre le prix et les variables numériques (pièces, salles de bain, distance au centre, surface, année de construction)
- Détection et exclusion des valeurs aberrantes sur la surface habitable (`BuildingArea`), avec recalcul de la corrélation prix/surface (0.09 → 0.56)
- Analyse de l'impact du nombre de salles de bain sur le prix, à nombre de pièces constant
- Comparaison prix médian par décennie de construction et par distance au centre
- Comparaison prix médian par type de bien et par région, avec croisement des deux

## Principaux insights

- La surface habitable est fortement corrélée au prix (0.56) une fois les erreurs de saisie exclues (biens à 0 m² ou à plus de 4 hectares).
- Passer de 1 à 2 salles de bain ajoute environ 121 000 $ au prix médian ; de 2 à 3, environ 244 000 $ (à nombre de pièces égal).
- S'éloigner du centre-ville fait baisser le prix : les régions les plus éloignées (Eastern/Northern/Western Victoria) sont aussi les moins chères.
- Le type de bien a un fort impact : les maisons se vendent nettement plus cher que les appartements, principalement à cause de la présence de terrain.

## Axes d'amélioration

Cette analyse est une **exploration de données (EDA)** descriptive, réalisée dans le temps imparti du business case. Deux prolongements possibles : pousser le nettoyage du dataset plus loin, et entraîner un modèle prédictif (régression) pour passer de l'observation à l'estimation chiffrée du prix d'un bien.

## Structure du repo

```
business-case-immobilier-melbourne/
├── business_case_immobilier_melbourne.ipynb   # notebook d'analyse
├── melb_data.csv                              # dataset source
├── images/                                     # graphiques clés exportés
└── requirements.txt
```

## Lancer le notebook en local

```bash
pip install -r requirements.txt
jupyter notebook business_case_immobilier_melbourne.ipynb
```

Le notebook lit directement `melb_data.csv` situé dans le même dossier.

## Outils utilisés

Python, pandas, matplotlib, seaborn, Jupyter Notebook.

## Compétences mobilisées

- Contrôle qualité des données : détection de valeurs manquantes et de valeurs aberrantes (surface à 0 m² ou supérieure à 4 hectares)
- Préparation et transformation de données avec Python/pandas avant analyse
- Analyse quantitative : calcul et interprétation de corrélations entre variables
- Traduction d'une question métier (comment fixer un prix) en analyse de données concrète
- Restitution de résultats sous forme de recommandations actionnables pour un métier non technique
