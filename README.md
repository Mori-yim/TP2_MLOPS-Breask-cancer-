Breast Cancer Classification & Model Deployment (TP2)
 Présentation du Projet
Ce projet est la seconde phase (TP2) de notre pipeline MLOps. Après l'analyse exploratoire (TP1), nous nous concentrons ici sur la modélisation prédictive, l'optimisation des performances et la création d'un pipeline de production pour le diagnostic automatique du cancer du sein.

L'objectif est d'atteindre une fiabilité maximale, en accordant une importance capitale au Recall (pour minimiser les faux négatifs en milieu médical).

 Workflow Technique
1. Benchmark Multi-Modèles
Implémentation et comparaison de 5 algorithmes de classification :

Régression Logistique (Baseline statistique)

Random Forest & XGBoost (Modèles d'ensemble)

SVM (Support Vector Machine)

K-Nearest Neighbors (k-NN)

2. Optimisation & Robustesse
Validation Croisée (K-Fold=5) : Évaluation de la stabilité des modèles sur différents sous-ensembles de données.

Tuning d'Hyperparamètres : Utilisation de GridSearchCV et RandomizedSearchCV pour maximiser le F1-Score.

Analyse de la Courbe ROC : Mesure de la capacité de discrimination (AUC) pour chaque modèle.

3. Interprétabilité & Diagnostic
Feature Importance : Identification des variables biologiques les plus critiques (ex: concave points_mean).

Analyse des Erreurs : Étude approfondie de la matrice de confusion pour réduire les risques médicaux.

 Pipeline MLOps & Déploiement
Le projet inclut une approche "Production-Ready" :

Pipeline Scikit-Learn : Intégration de la standardisation et du modèle dans un objet unique pour éviter les fuites de données (data leakage).

Persistance : Sauvegarde du modèle final au format .joblib.

API de Prédiction : Fonction predict_breast_cancer documentée et prête à être intégrée dans un service backend (Java Spring Boot, etc.).
