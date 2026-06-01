# Football Data Engineering avec PySpark
### Statistiques, KPIs et Champions de Bundesliga (2000–2015)

---

## Description

Pipeline de données complet construit avec **PySpark** pour analyser les performances des équipes de Bundesliga saison par saison.  
Le projet couvre l'ingestion de données brutes CSV jusqu'à la visualisation des champions, en passant par des agrégations avancées, des window functions et un stockage optimisé en **Parquet partitionné**.

---

## Structure du projet

```
football-pyspark/
├── football_pipeline.ipynb       # Notebook Colab principal
├── football_stats_partitioned/   # Parquet — toutes les équipes, partitionné par saison
├── football_top_teams/           # Parquet — champions uniquement
├── champions_analysis.png        # Visualisations matplotlib
├── ensemble de données.csv       # Dataset source
└── README.md
```

---

## Pipeline — Étapes principales

| Étape | Description |
|-------|-------------|
| 1 | Chargement du CSV dans un DataFrame PySpark |
| 2 | Création des colonnes indicatrices : `HomeTeamWin`, `AwayTeamWin`, `GameTie` |
| 3 | Filtrage : Bundesliga (D1) + saisons 2000–2015 |
| 4 | Agrégations `GroupBy` home & away séparément |
| 5 | Jointure `df_home_matches` + `df_away_matches` → `df_merged` |
| 6 | Colonnes synthétiques : `GoalsScored`, `WinPercentage`, `GoalDifferentials`, etc. |
| 7 | **Window Functions** : `TeamPosition` par saison (classement par WinPercentage puis GoalDifferentials) |
| 8 | Extraction des champions (`TeamPosition = 1`) + export Parquet |
| 9 | Visualisations matplotlib (Win%, Buts marqués, GoalDifferentials) |
| 10 | Dashboard Power BI avec filtres dynamiques par saison et équipe |

---

## KPIs calculés

| Colonne | Description |
|---------|-------------|
| `GoalsScored` | Total buts marqués (domicile + extérieur) |
| `GoalsAgainst` | Total buts encaissés |
| `GoalDifferentials` | Buts marqués − Buts encaissés |
| `WinPercentage` | Victoires / Total matchs |
| `GoalsPerGame` | Moyenne de buts marqués par match |
| `GoalsAgainstPerGame` | Moyenne de buts encaissés par match |
| `TeamPosition` | Classement de l'équipe dans sa saison |

---

## Datasets Parquet

### `football_stats_partitioned/`
Toutes les équipes, partitionné par saison.  
Utilisé pour les analyses globales et le dashboard Power BI.

### `football_top_teams/`
Champions uniquement (`TeamPosition = 1` par saison).  
Utilisé pour les visualisations et comparaisons entre champions.

---

## Visualisations

Trois graphiques générés avec **Matplotlib** :

- **Win Percentage** des champions par saison
- **Buts marqués** par saison
- **Goal Differential** par saison

> Bayern Munich mis en évidence en rouge, les autres champions en bleu.

---

## Lancer le projet

### 1. Ouvrir sur Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

### 2. Installer PySpark

```python
!pip install pyspark
```

### 3. Uploader le dataset

Uploader `ensemble de données.csv` dans l'environnement Colab, puis exécuter les cellules dans l'ordre.

### 4. Outputs générés

Après exécution complète :
- Deux dossiers Parquet dans `/content/`
- Un fichier `champions_analysis.png`

---

## Stack technique

| Outil | Usage |
|-------|-------|
| PySpark | Traitement distribué des données |
| Google Colab | Environnement d'exécution |
| Matplotlib / Seaborn | Visualisations |
| Power BI Desktop | Dashboard interactif |
| Parquet | Format de stockage optimisé |

---

## Résultats — Champions par saison

| Saison | Champion | Win% |
|--------|----------|------|
| 2000 | Bayern Munich | 56% |
| 2001 | Leverkusen | 62% |
| 2002 | Bayern Munich | 68% |
| 2003 | Werder Bremen | 65% |
| 2004 | Bayern Munich | 71% |
| 2005 | Bayern Munich | 65% |
| 2006 | Stuttgart | 62% |
| 2007 | Bayern Munich | 65% |
| 2008 | Wolfsburg | 62% |
| 2009 | Bayern Munich | 59% |
| 2010 | Dortmund | 68% |
| 2011 | Dortmund | 74% |
| 2012 | Bayern Munich | 85% |
| 2013 | Bayern Munich | 85% |
| 2014 | Bayern Munich | 74% |
| 2015 | Bayern Munich | 82% |

---

## Auteur

**Omar Hitar**  
Formation : [INT-Maroc] DATA Analyst  
Période : 18/05/2026 – 22/05/2026
