# NBA Player Performance Analytics — Multivariate Modeling & Clustering System

**2023 playoff analysis | R · Composite metrics · PCA · K-means · Power BI**

Player evaluation involves scoring, playmaking, rebounding and defensive activity—not points alone. This project combines exploratory analysis, an interpretable weighted performance score, dimensionality reduction and statistical player segmentation, with analytical graphics and a Power BI reporting layer.

![Power BI Executive Dashboard](dashboard_preview_nba_2023.png)

*Original dashboard: player comparisons, contribution breakdowns and exploration of performance patterns.*

## Executive overview

- Constructed an equal-coefficient composite score from five counting statistics.
- Explored relationships among offensive and defensive metrics using correlations and comparative visualizations.
- Standardized nine features for principal component analysis (PCA).
- Applied K-means to the first two principal components to identify three statistical player groups.
- Communicated the results using R visualization and Power BI.

## Business problem and transferable application

A single metric can obscure other types of player contribution. The analytical framework explores multidimensional performance, differences across player groups and patterns among player statistics. Similar methods can be used for customer segmentation, product analysis and multi-metric operational scoring when appropriate measures and validation are defined.

## Core modeling framework

### Composite performance score

The original R script defines its comparison index as:

```text
Weighted_Score = 0.20 × PTS + 0.20 × AST + 0.20 × TRB
               + 0.20 × STL + 0.20 × BLK
```

PTS = points, AST = assists, TRB = total rebounds, STL = steals and BLK = blocks. These are raw input statistics, not z-scores. Equal coefficients do not mean equal influence when metrics differ in magnitude. Playing time, games played and role can affect totals and rankings; this is a descriptive comparison, not an estimate of complete player value.

![Top Players](visuals_nba_2023_playoffs/top_overall_weighted.png)

*The saved top-player comparison breaks the weighted score into its component statistics.*

### Correlation analysis

![Correlation Heatmap](visuals_nba_2023_playoffs/correlation_heatmap.png)

Explore relationships between observed statistics, including scoring, assists, rebounding and defensive activity. Correlation describes association, not causation or player quality.

### Principal component analysis

The R workflow selects nine input features: PTS, AST, TRB, STL, BLK, field-goal percentage, three-point percentage, free-throw percentage and turnovers. It standardizes these before PCA. The original two-dimensional visualization reports approximately 63% explained variance; the original workbook is not included, so the figure has not been independently recomputed.

### K-means segmentation

An exploratory elbow plot examines within-cluster variation in the standardized feature space. The final model uses K=3 on the first two principal components with a fixed random seed.

![Elbow Method](visuals_nba_2023_playoffs/elbow_method.png)

![PCA Clustering](visuals_nba_2023_playoffs/pca_clustering_roles.png)

Clusters are ordered by mean weighted performance score and given descriptive labels such as Superstars, Starters and Role Players. Those are interpretations assigned after clustering, not supervised labels or verified roster roles. The elbow analysis and final clustering use different spaces; K=3 is an exploratory modeling choice rather than a uniquely established optimum.

## Performance analysis gallery

### Scoring composition
![Scoring Breakdown](visuals_nba_2023_playoffs/top_scorers_shooting.png)

Two-point, three-point and free-throw contributions illustrate how scoring totals are constructed.

### Playmaking
![Assist vs Turnover Analysis](visuals_nba_2023_playoffs/assist_turnover.png)

Assists and turnovers reveal different dimensions of ball handling and playmaking output.

### Defensive activity
![Steals vs Fouls](visuals_nba_2023_playoffs/steals_fouls.png)

![Blocks vs Fouls](visuals_nba_2023_playoffs/blocks_fouls.png)

These charts explore defensive counting statistics alongside fouls. They are not standalone defensive ratings.

### Rebounding
![Rebounding Breakdown](visuals_nba_2023_playoffs/rebound_breakdown.png)

Offensive and defensive rebounds illustrate distinct contributions to possessions.

## Workflow and reproducibility

1. Supply a permitted copy of the original Excel workbook containing the Playoff Totals sheet. Set NBA_PLAYOFF_WORKBOOK or use the default path `data/NBA_2023_Playoff_Data_Analysis.xlsx`.
2. Install the R packages imported by [nba_23_playoff_player_analysis.R](nba_23_playoff_player_analysis.R), including the data processing and visualization libraries.
3. Run the R script from the project directory.
4. Review the original Power BI report and analytical visuals against the generated outputs.

The original source workbook is not included in this repository. The saved dashboard and figures are historical artifacts; R execution, PCA and cluster fitting have not been independently reproduced in this documentation revision. The dashboard's weighted score measure should be checked against the R implementation before claiming exact cross-tool identity.

## Tools and skills

R / RStudio, tidyverse, dplyr, ggplot2, ggcorrplot, factoextra, PCA, K-means and Power BI. This project demonstrates exploratory analysis, composite metric design, feature scaling, dimensionality reduction, clustering, visualization and interpretation.

The [earlier dashboard-only implementation](https://github.com/KevinTurnerii/NBA-2023-Playoff-Player-Performance) remains part of the project history.
