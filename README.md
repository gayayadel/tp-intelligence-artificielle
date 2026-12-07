# Travaux pratiques d'intelligence artificielle

Ensemble de TP d'apprentissage automatique réalisés en Python (scikit-learn, pandas, seaborn).

| TP | Sujet | Fichier |
|----|-------|---------|
| Titanic | Modèle **k plus proches voisins (kNN)** pour prédire la survie des passagers, optimisation des hyperparamètres et probabilités avec `predict_proba` | `rapports/titanic-knn.pdf` |
| Chiens et chats | **Classification d'images** (jeu de 1 000 photos au format HDF5) | `rapports/classification-chiens-chats.pdf` |
| Données biologiques | Projet avec des biologistes : statistiques descriptives sous **jamovi**, puis **prédiction** (régression logistique, K-means) en Python | `notebooks/prediction-donnees-biologiques.ipynb`, `rapports/analyse-statistique-jamovi.pdf` |

## Utilisation

```bash
pip install numpy pandas seaborn matplotlib scikit-learn openpyxl jupyter
jupyter notebook notebooks/prediction-donnees-biologiques.ipynb
```

> Les jeux de données d'origine (fichiers Excel des biologistes, images HDF5) ne sont pas inclus dans ce dépôt.

## Auteurs

- Gaya Yadel
- Nesrine Taleb et Mohamed Said Souidi (projet de données biologiques)
