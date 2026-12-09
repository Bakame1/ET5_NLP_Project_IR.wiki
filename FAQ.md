# Moteur de Recherche d'Information - Projet ET5_NLP

Bienvenue sur le wiki du projet **Information Retrieval** réalisé par **Titouan BEAUVERGER**, **Morgan PHILIPPE** et **Marko BABIC**.

## Présentation

Ce projet implémente un moteur de recherche d'information sur un corpus de **2000 articles Wikipédia** en français. Il combine deux approches complémentaires :

- **TF-IDF + Similarité Cosinus** pour une récupération rapide des documents candidats.
- **Cross-Encoder (Reranking)** pour un classement sémantique précis des résultats.

L'objectif est de répondre à des requêtes en retournant les documents les plus pertinents, avec une évaluation quantitative des performances via des métriques standards (P@k, R@k, MRR, MAP).

## Fonctionnalités principales

- **Interface Streamlit** interactive pour la recherche et l'évaluation.
- **Pipeline en ligne de commande** pour l'automatisation.
- **Prétraitement avancé** : nettoyage du bruit Wikipédia, lemmatisation, suppression des stop words avec spaCy.
- **Indexation TF-IDF** avec index inversé pour accélérer les recherches.
- **Reranking sémantique** avec le modèle `cross-encoder/ms-marco-MiniLM-L-6-v2`.
- **Évaluation** complète avec les métriques P@k, R@k, MRR et MAP.

## Navigation dans le wiki

Utilisez la barre latérale (sidebar) à gauche pour naviguer entre les différentes sections du projet.

## Résultats clés

- **MRR** : 0.9621
- **MAP** : 0.9621
- **P@1** : 0.9592
- **R@5** : 0.9592
- **R@10** : 0.9796

Le système identifie le document pertinent en première position dans plus de 95 % des cas.