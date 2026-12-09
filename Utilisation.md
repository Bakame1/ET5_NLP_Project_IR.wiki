# Utilisation

Le projet peut être utilisé de trois manières : via l'interface Streamlit, via le pipeline en ligne de commande, ou en exécutant des modules individuels.

## 1. Interface Streamlit (recommandé)

L'interface offre deux modes : **Recherche Interactive** et **Évaluation Complète**.

### Lancer l'interface

```bash
streamlit run app.py
```

### Mode Recherche Interactive

- Saisissez une requête dans la barre de recherche.
- Configurez les paramètres dans la barre latérale (nombre de résultats `k`, `top-k` pour le reranking, activation du reranking).
- Cliquez sur **Rechercher**.
- Les résultats s'affichent avec le nom du document, le score de similarité et un extrait.

### Mode Évaluation Complète

- Configurez les paramètres dans la barre latérale.
- Cliquez sur **Lancer le pipeline d'évaluation**.
- Les métriques (MRR, MAP, P@k, R@k) sont calculées sur l'ensemble des requêtes de `requetes.jsonl`.
- Les résultats peuvent être téléchargés au format JSON.

## 2. Pipeline en ligne de commande

```bash
python pipeline.py --k 10 --top-k 30 --rerank
```

**Options disponibles :**

| Option | Description | Défaut |
|--------|-------------|--------|
| `--k` | Nombre de résultats finaux par requête | 10 |
| `--top-k` | Nombre de documents TF-IDF envoyés au cross-encoder | 30 |
| `--rerank` | Active le reranking avec le cross-encoder | Désactivé |
| `--force-preprocess` | Force le prétraitement des documents | - |
| `--force-tfidf` | Force le recalcul du modèle TF-IDF | - |

## 3. Modules individuels

### Prétraitement seul

```bash
python preprocess.py
```

Cela nettoie et tokenise les documents, puis sauvegarde le résultat dans `preprocessed_data.pkl`.

### Indexation et recherche

```bash
python indexation.py
```

Cela construit le modèle TF-IDF et l'index inversé, et permet d'effectuer des recherches.

## Conseils d'utilisation

- Pour un bon compromis entre vitesse et précision, utilisez `top-k` = 3 à 5 fois le nombre de résultats finaux `k`.
- Le reranking améliore la pertinence mais augmente le temps de réponse (quelques secondes par requête).
- Le TF-IDF seul est très rapide (quelques millisecondes par requête).