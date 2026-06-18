# Traffic Volume Forecasting

Comparaison de trois familles de modèles pour la prévision horaire du trafic routier : baselines, modèles statistiques classiques (SARIMA) et Machine Learning (Random Forest, XGBoost).

## Problématique

Comment prévoir le volume de trafic routier heure par heure, et quelle approche — statistique classique ou Machine Learning — donne les meilleures prévisions ?

## Dataset

- **Source** : Metro Interstate Traffic Volume (Kaggle)
- 48 204 lignes · données horaires 2016–2018 · trafic sur autoroute américaine

## Pipeline

| Étape | Méthode |
|---|---|
| EDA | Nettoyage, décomposition, ACF/PACF, test ADF |
| Baselines | Naive, Seasonal Naive, Window Average |
| Modèle statistique | SARIMA (auto_arima) |
| Machine Learning | Random Forest, XGBoost |
| Évaluation | MAE, RMSE, MAPE — split chronologique |

## Résultats

| Modèle | MAE | RMSE |
|---|---|---|
| **XGBoost** | 136.2 | 212.0 |
| Random Forest | 148.3 | 230.8 |
| Seasonal Naive | 489.8 | 967.0 |
| Naive | 588.8 | 816.8 |
| SARIMA | 664.9 | 932.1 |
| Window Average | 1713.2 | 1953.7 |

XGBoost l'emporte avec un MAE 4× meilleur que la meilleure baseline et 5× meilleur que SARIMA.

## Environnement

Python · Kaggle Cloud · statsmodels · scikit-learn · XGBoost

## Auteurs

Meryem El Biach · Hind El Harrab — ENSIAS D2S 2025–2026