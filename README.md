# 🏆 2026 FIFA World Cup Predictor

Une application web d'intelligence artificielle qui prédit les résultats de la Coupe du Monde 2026 en combinant un modèle **XGBoost** et les classements **Elo historiques de Kaggle**.

## 📊 Architecture du Projet
L'application fonctionne selon le pipeline de données suivant :



1. **Data Ingestion :** Récupération de 49 000+ matchs internationaux et des scores Elo historiques.
2. **Feature Engineering :** Alignement temporel des forces des équipes (calcul de la différence Elo à la date exacte du match).
3. **Machine Learning :** Entraînement d'un classifieur XGBoost (Précision : ~50% sur 3 issues, largement supérieur au hasard de 33%).

## 🚀 Tester l'application
L'interface utilisateur est disponible en direct ici : https://huggingface.co/spaces/lynahamadou/world-cup-2026-predictor
