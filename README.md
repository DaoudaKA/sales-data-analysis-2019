# 📊 Analyse des ventes d'une entreprise e-commerce (2019)

Projet de Data Analyse complet basé sur un an de données de ventes (186 850 commandes, 12 fichiers CSV mensuels) d'une entreprise e-commerce américaine. L'objectif est d'extraire des insights business actionnables à partir de données brutes, du nettoyage jusqu'aux recommandations.

## 🎯 Objectifs du projet

- Consolider et nettoyer des données de ventes réparties sur 12 fichiers mensuels
- Répondre à des questions business concrètes (saisonnalité, géographie, comportement d'achat, cross-selling)
- Produire des visualisations claires et des recommandations exploitables

## 🛠️ Stack technique

- **Python** (Pandas, Matplotlib, Seaborn)
- **Jupyter Notebook**
- Manipulation de données : nettoyage, feature engineering, agrégations
- Analyse d'association (cross-selling) via `itertools.combinations`

## 📁 Structure du projet

```
├── data-sales/                  # 12 fichiers CSV bruts (un par mois, 2019)
├── output/                      # Résultats exportés (CSV)
│   ├── sales_by_month.csv
│   ├── sales_by_city.csv
│   └── orders_by_hour.csv
├── sales.ipynb                  # Notebook principal
└── README.md
```

## 🔄 Méthodologie

### 1. Chargement & fusion
Consolidation des 12 fichiers CSV mensuels en un seul DataFrame (186 850 lignes initiales).

### 2. Nettoyage des données
- Suppression de 545 lignes entièrement vides
- Suppression de 355 lignes correspondant à des en-têtes dupliqués insérés par erreur dans les données
- Conversion des types de colonnes (`Quantity Ordered` et `Price Each` en numérique, `Order Date` en datetime)
- **Résultat : 185 950 lignes propres et exploitables**

### 3. Feature engineering
Création de 4 nouvelles colonnes à partir des données brutes :
- `Month` : mois de la commande
- `Sales` : chiffre d'affaires par ligne (quantité × prix unitaire)
- `City` : ville extraite de l'adresse de livraison
- `Hour` : heure de la commande

### 4. Analyse exploratoire (EDA)
Cinq questions business ont guidé l'analyse, chacune associée à une visualisation.

## 💡 Insights clés & recommandations

| # | Insight | Recommandation |
|---|---------|-----------------|
| 1 | Le CA est maximal en décembre (~4,6M$) et minimal en janvier (~1,8M$), soit un écart de +150% | Renforcer stock et campagnes publicitaires dès octobre |
| 2 | San Francisco et Los Angeles concentrent la majorité du chiffre d'affaires | Prioriser la logistique et les entrepôts sur ces zones |
| 3 | Deux pics de commandes se dégagent : vers 12h et vers 19h | Diffuser les publicités juste avant ces créneaux (11h et 18h) |
| 4 | Les téléphones sont très souvent achetés avec leur câble de charge correspondant | Mettre en place des suggestions automatiques de type "fréquemment acheté ensemble" |
| 5 | Les produits bon marché génèrent un volume élevé de ventes, les produits chers un CA élevé malgré un faible volume | Équilibrer la mise en avant entre produits d'appel (volume) et produits premium (marge) |

## 📈 Aperçu des visualisations

- Ventes totales par mois (bar chart)
- Ventes totales par ville (bar chart)
- Nombre de commandes par heure (line chart)
- Top 10 des paires de produits les plus achetées ensemble
- Quantité vendue vs prix moyen par produit (double axe)

## 🚀 Pistes d'amélioration

- Intégrer les données dans un dashboard interactif (Power BI / Looker Studio)
- Automatiser le pipeline de nettoyage avec un script réutilisable pour de futures années de données
- Ajouter une segmentation client (RFM) si les données clients sont disponibles

## 👤 Auteur

Projet réalisé dans le cadre d'un portfolio Data Analyst / Business Intelligence.
