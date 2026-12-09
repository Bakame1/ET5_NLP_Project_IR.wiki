# Interface Streamlit

L'interface utilisateur est développée avec **Streamlit**, un framework Python qui permet de créer des applications web interactives.

## Fonctionnalités

### 1. Recherche Interactive

- Barre de recherche pour saisir une requête.
- Paramètres configurables dans la barre latérale :
  - Nombre de résultats finaux \(k\).
  - Nombre de documents pour le reranking (`top-k`).
  - Activation/désactivation du reranking.
  - Options avancées : forcer le prétraitement, forcer le recalcul du TF-IDF.
- Affichage des résultats avec :
  - Rang.
  - Identifiant du document (`wiki_XXXXXX.txt`).
  - Score de similarité.
  - Nombre de tokens.
  - Extrait des 100 premiers tokens.

### 2. Évaluation Complète

- Bouton pour lancer l'évaluation sur toutes les requêtes de `requetes.jsonl`.
- Affichage des métriques : MRR, MAP, P@1, P@5.
- Tableau détaillé de la précision et du rappel par \(k\).
- Téléchargement des résultats au format JSON.

### 3. Paramétrage

- **Nombre de résultats finaux (k)** : curseur de 1 à 20.
- **Top-k pour reranking** : curseur de 10 à 100.
- **Activer le reranking cross-encoder** : case à cocher.
- **Options avancées** :
  - Forcer le prétraitement.
  - Forcer le recalcul TF-IDF.

## Lancement

```bash
streamlit run app.py
```

L'application s'ouvre dans le navigateur à l'adresse `http://localhost:8501`.

## Captures d'écran

*(Des captures d'écran de l'interface sont disponibles dans le rapport PDF.)*