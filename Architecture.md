# Architecture du projet

## Fichiers principaux

| Fichier | Description |
|---------|-------------|
| `app.py` | Interface Streamlit avec recherche interactive et évaluation. |
| `pipeline.py` | Pipeline complet : prétraitement → TF-IDF → reranking → évaluation. |
| `preprocessing_all_text.py` | Prétraitement des documents Wikipédia (nettoyage, tokenisation, lemmatisation). |
| `indexation.py` | Construction du modèle TF-IDF, de l'index inversé et de la similarité cosinus. |
| `evaluation.py` | Implémentation des métriques d'évaluation (P@k, R@k, MRR, MAP). |

## Fichiers générés

| Fichier | Description |
|---------|-------------|
| `preprocessed_data.pkl` | Documents nettoyés et tokenisés, sérialisés pour une réutilisation rapide. |
| `tfidf_model.pkl` | Modèle TF-IDF sauvegardé (matrice et vectoriseur). |
| `evaluation_results.json` | Résultats des métriques d'évaluation. |

## Données

| Élément | Description |
|---------|-------------|
| `wiki_split_extract_2k/` | Répertoire contenant les 2000 articles Wikipédia au format `.txt`. |
| `requetes.jsonl` | Fichier de requêtes de test avec le document attendu (ground truth). Chaque ligne est un objet JSON : `{"Answer file": "wiki_042186.txt", "Queries": ["course à pied", "trail"]}`. |

## Structure du dépôt

```
ET5_NLP_Project_IR/
├── app.py
├── pipeline.py
├── preprocess.py
├── preprocessing_all_text.py
├── indexation.py
├── evaluation.py
├── ranking.py
├── requirements.txt
├── README.md
├── ET5_NLP_IR_Report.pdf
├── wiki_split_extract_2k/
├── requetes.jsonl
├── preprocessed_data.pkl (généré)
├── tfidf_model.pkl (généré)
└── evaluation_results.json (généré)
```

## Flux de données

1. Les fichiers texte de `wiki_split_extract_2k/` sont lus et prétraités.
2. Les données prétraitées sont sauvegardées dans `preprocessed_data.pkl`.
3. L'indexation construit la matrice TF-IDF et l'index inversé, sauvegardés dans `tfidf_model.pkl`.
4. Les requêtes de `requetes.jsonl` sont utilisées pour l'évaluation ou la recherche interactive.