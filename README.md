<<<<<<< HEAD
# machinelearning
Publication de mes projets public de machine learning
=======
# House Price Prediction 🏠

## 🎯 Objectif
Prédire le prix d’une maison à partir de ses caractéristiques à l’aide de plusieurs algorithmes de Machine Learning.

## 📊 Dataset
Dataset Kaggle : House Prices - Advanced Regression Techniques.

## ⚙️ Technologies utilisées
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn

## 🔍 Étapes du projet
- Analyse exploratoire des données (EDA)
- Nettoyage des données
- Feature engineering
- Entraînement de plusieurs modèles
- Évaluation des performances (RMSE, R²)
- Comparaison des modèles

## 🤖 Modèles utilisés
- Régression Linéaire
- Random Forest Regressor
- XGBoost Regressor

## 📈 Résultats
Le modèle XGBoost obtient les meilleures performances avec le RMSE le plus faible et le R² le plus élevé.

## 🚀 Améliorations futures
- Feature selection avancée
- Optimisation des hyperparamètres (GridSearch)
- Déploiement via Streamlit ou Flask

## 🛠️ Problèmes rencontrés et solutions


### 1. Gestion des valeurs manquantes
De nombreuses variables contenaient des valeurs manquantes (NaN), ce qui empêchait un nettoyage simple par suppression des lignes.

**Solution apportée :**
- Suppression des colonnes avec trop de valeurs manquantes
- Remplacement par la médiane pour les variables numériques
- Remplacement par la modalité la plus fréquente pour les variables catégorielles

---

### 2. Encodage des variables catégorielles
Les modèles de Machine Learning ne pouvaient pas être entraînés directement à cause de la présence de colonnes de type `object`.

**Solution apportée :**
- Encodage des variables catégorielles avec `pd.get_dummies()`
- Activation de l’option `drop_first=True` pour éviter la multicolinéarité
>>>>>>> 33bbea2 (Initial commit - House price prediction)
