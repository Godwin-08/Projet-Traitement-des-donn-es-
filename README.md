# Audit & Pipeline de Données E-Commerce — Olist

[Consulter l’étude de cas complète](https://godwin-elie-portfolio.vercel.app/fr/projects/olist)

## Contexte & Problématique

Projet académique réalisé en binôme sur les données publiques de la marketplace brésilienne Olist (2016–2018, 9 tables relationnelles).

Objectif : construire un jeu d’analyse fiable sans perte ni double comptage afin d’analyser la performance logistique et la satisfaction client.

## Architecture du pipeline de préparation (Data Engineering / Data Cleaning)

- Consolidation de 9 tables relationnelles : `orders`, `order_items`, `order_payments`, `order_reviews`, `customers`, `products`, `sellers`, `geolocation`, `category_translation`.
- Prévention du double comptage : agrégation préalable des tables à cardinalité multiple (`order_items` et `order_payments`) au grain `order_id` avant les jointures.
- Contrôles de qualité et filtrage aboutissant à un jeu d’analyse final de **96 252 commandes**.

## Résultats clés vérifiés

| Indicateur | Résultat |
|---|---:|
| Commandes dans le jeu d’analyse final | **96 252** |
| Commandes disposant des dates nécessaires au calcul des délais | **96 244** |
| Délai moyen de livraison | **12,1 jours** |
| Délai médian de livraison | **10 jours** |
| Commandes livrées en retard | **6,8 %** (**6 531** sur 96 244) |

## Limites méthodologiques

- Huit commandes ne disposent pas des timestamps nécessaires au calcul des délais et sont exclues de l’échantillon logistique (96 244 commandes).
- Le lien observé entre délai de livraison et satisfaction est une association, pas une preuve de causalité ; les prix, la qualité des produits et le service client ne sont pas contrôlés dans une analyse multivariée.
- Le classement des ventes par catégorie est exclu des résultats validés : attribuer le montant total d’une commande multi-produits à la catégorie de son premier article introduit un biais.
- Le GMV d’environ **13,2 M BRL** correspond au prix brut des articles, pas à un revenu net ni à un bénéfice.
- Les distributions de délais ne pondèrent pas les cohortes par leur volume ; les écarts régionaux ne permettent pas d’isoler l’effet des distances, des transporteurs ou des infrastructures avec les seules données analysées.
- La visualisation exploratoire des notes par statut de livraison n’est pas retenue dans les résultats finaux, les volumétries sous-jacentes n’ayant pas été confirmées indépendamment.

## Aperçu visuel

![Analyse des délais de livraison Olist](https://raw.githubusercontent.com/Godwin-08/portfolio/main/public/images/projects/olist-delais-livraison.png)

## Structure du projet

- `project_notebook_final.ipynb` : notebook principal d’analyse.
- `reports/figures/` : graphiques présents dans le dépôt.
- Les CSV sources et `df_final.csv` ne sont pas inclus dans le dépôt ; le notebook génère ce dernier localement pendant l’exécution.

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
   pip install pandas numpy matplotlib seaborn notebook
   ```
3. Téléchargez séparément les neuf fichiers CSV du dataset depuis Kaggle (ils ne sont pas fournis dans le dépôt). Créez localement `data/raw/` et `data/processed/` à la racine, puis placez les CSV dans `data/raw/`. Le notebook lit les données depuis ce dossier et exporte `df_final.csv` dans `data/processed/`.
4. Lancez le notebook :
   ```bash
   jupyter notebook project_notebook_final.ipynb
   ```
