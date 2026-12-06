# Spark SQL et Spark MLlib : requêtes sur les JO et prédiction du churn

Deux notebooks PySpark :

1. **Spark SQL sur les médailles olympiques** (`notebooks/01_spark_sql_jeux_olympiques.ipynb`) : chargement d'un CSV de quatre façons (RDD, DataFrame texte, CSV brut, schéma explicite), requêtes en SQL et avec l'API DataFrame, écriture en JSON.
2. **Prédiction du churn télécom** (`notebooks/02_prediction_churn_mllib.ipynb`) : exploration en Spark SQL, pipeline MLlib, comparaison de trois modèles d'arbres par validation croisée, évaluation sur un jeu de test séparé.

Travail réalisé dans le cadre du cours *Big Data Technologies* (Polytech Nice Sophia, 2026-2027).

## Résultats : prédiction du churn

Jeu de données : 2 666 clients en apprentissage, 667 en test, 14,6 % de départs.

| Modèle | AUC ROC | AUC PR | Précision | Rappel |
|---|---|---|---|---|
| Arbre de décision | 0,837 | 0,469 | 0,46 | 0,81 |
| Forêt aléatoire | **0,934** | **0,864** | **0,88** | 0,72 |
| Gradient boosting | 0,911 | 0,810 | 0,65 | **0,84** |

Scores mesurés sur le jeu de test, jamais utilisé pendant l'apprentissage ni le réglage des hyperparamètres.

![Taux de churn selon les appels au service client](figures/churn_service_client.png)

![Courbes ROC](figures/churn_roc.png)

Ce qu'on retient :
- à partir de 4 appels au service client, le taux de départ passe d'environ 10 % à plus de 48 % ;
- les clients avec l'option internationale partent près de quatre fois plus souvent (44 % contre 11 %) ;
- les minutes consommées en journée, les appels au service client et l'option internationale sont les trois variables les plus importantes pour tous les modèles ;
- la forêt aléatoire fait peu de fausses alertes, le gradient boosting rate moins de départs : le choix dépend du coût d'une offre de fidélisation.

## Points de méthode

- **Classes déséquilibrées** : plutôt que de supprimer des clients fidèles pour équilibrer les classes, chaque client reçoit un poids inversement proportionnel à la fréquence de sa classe (`weightCol`). Aucune donnée n'est perdue.
- **Mesure adaptée** : l'exactitude n'est pas utilisée pour choisir le modèle, car prédire « ne part jamais » donnerait déjà 85 %. Les modèles sont comparés sur l'aire sous les courbes ROC et précision-rappel, calculées à partir de la probabilité prédite et pas de la classe 0/1.
- **Codage fixe de la cible** : `churn` est converti directement en 0/1 (1 = départ). Un `StringIndexer` numérote les classes par fréquence, et le codage pourrait changer d'un jeu de données à l'autre.
- **Variables redondantes retirées** : les montants facturés sont exactement proportionnels aux minutes (corrélation de 1).
- **Pipeline** : encodage, assemblage des variables et modèle sont regroupés dans un `Pipeline` MLlib, appris sur l'apprentissage seul puis appliqué tel quel au test.

## Résultats : Spark SQL

- La requête SQL et la requête écrite avec l'API DataFrame donnent le même résultat et le même plan d'exécution, car elles passent par le même optimiseur (Catalyst).
- Le fichier contient une ligne par athlète médaillé. En football, une médaille d'équipe y apparaît donc une quinzaine de fois : pour compter les médailles d'un pays, il faut compter les épreuves distinctes.
- Spark écrit un dossier `usa_medals.json/` contenant un fichier `part-*.json` par partition et un fichier `_SUCCESS`.

![Top 10 des nations](figures/olympics_top10.png)

## Lancer les notebooks

Les notebooks sont déjà exécutés : les résultats sont visibles directement sur GitHub. Pour les relancer, il faut Python 3.9 ou plus et Java 17 ou plus (Spark tourne sur la JVM).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Puis ouvrir les notebooks dans VS Code ou Jupyter et choisir le noyau `.venv`. Spark tourne en mode local, sans cluster ni Docker.

## Données

- `data/olympics.csv` : médaillés des Jeux olympiques d'été de 1896 à 2012 (31 165 lignes).
- `data/churn-train.csv`, `data/churn-test.csv` : clients d'un opérateur télécom, jeu de données public dérivé du challenge Orange de la KDD Cup 2009.

## Structure

```
.
├── data/          # les trois fichiers CSV
├── notebooks/     # 01 Spark SQL, 02 churn MLlib
├── figures/       # graphiques générés par les notebooks
└── requirements.txt
```
