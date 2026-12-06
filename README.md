# Audit & Pipeline de Données E-Commerce — Olist

[Consulter l’étude de cas complète](https://godwin-elie-portfolio.vercel.app/fr/projects/olist)

## Contexte & Problématique

Projet académique réalisé en binôme sur les données publiques de la marketplace brésilienne Olist (2016–2018, 9 tables relationnelles).

Objectif : construire un jeu d’analyse fiable sans perte ni double comptage afin de piloter la performance logistique, la satisfaction client et la rentabilité par catégorie.

## Architecture du pipeline de préparation (Data Engineering / Data Cleaning)

- Consolidation de 9 tables relationnelles : `orders`, `order_items`, `order_payments`, `order_reviews`, `customers`, `products`, `sellers`, `geolocation`, `category_translation`.
- Prévention du double comptage : agrégation préalable des tables à cardinalité multiple (`order_items` et `order_payments`) au grain `order_id` avant les jointures.
- Contrôles de qualité et filtrage aboutissant à un jeu d’analyse final de **96 252 commandes**.

## Résultats clés vérifiés

| Indicateur | Résultat |
|---|---:|
| Commandes dans le jeu d’analyse final (`df_final.csv`) | **96 252** |
| Commandes disposant des dates nécessaires au calcul des délais | **96 244** |
| Délai moyen de livraison | **12,1 jours** |
| Délai médian de livraison | **10 jours** |
| Commandes livrées en retard | **6,8 %** (**6 531** sur 96 244) |

## Aperçu visuel

![Analyse des délais de livraison Olist](https://raw.githubusercontent.com/Godwin-08/portfolio/main/public/images/projects/olist-delais-livraison.png)

## Structure du projet

- `project_notebook.ipynb` : notebook principal d’analyse.
- `data/raw/` : jeux de données Olist bruts.
- `data/processed/` : tables préparées ou exportées, dont `df_final.csv`.
- `reports/figures/` : graphiques et schémas générés par le notebook.

## Technologies utilisées

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

Brazilian E-Commerce Public Dataset by Olist — Kaggle.

## Installation

1. Clonez ce dépôt.
2. Installez les dépendances nécessaires :
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Placez les fichiers CSV dans `data/raw/`, puis lancez `project_notebook.ipynb`.
