# Reranking avec Cross-Encoder

Le TF-IDF et la similarité cosinus sont rapides mais peinent à comprendre le sens sémantique d'une requête. Pour améliorer la pertinence, nous ajoutons une étape de **reranking** utilisant un **cross-encoder**.

## Principe

Un cross-encoder prend en entrée une paire **(requête, document)** et les analyse conjointement. Contrairement aux bi-encodeurs qui traitent la requête et le document séparément, le cross-encoder modélise les interactions entre les termes des deux textes, capturant ainsi des relations sémantiques complexes. Il retourne un score unique de pertinence.

## Modèle utilisé

Nous utilisons le modèle pré-entraîné **`cross-encoder/ms-marco-MiniLM-L-6-v2`** de la bibliothèque `sentence-transformers`. Il a été entraîné sur le dataset **MS MARCO**, un corpus massif de requêtes et documents issus de recherches web réelles, ce qui lui confère une bonne capacité de généralisation.

## Déroulement du reranking

1. **Récupération des candidats** : le TF-IDF sélectionne les `top-k` documents les plus pertinents (par exemple, 30).
2. **Création des paires** : pour chaque document candidat, une paire `[requête, texte du document]` est créée.
3. **Calcul des scores** : le cross-encoder calcule un score de pertinence pour chaque paire via `cross_encoder.predict(pairs)`.
4. **Tri final** : les documents sont triés par score décroissant, et les `k` premiers sont retournés.

## Avantages

- **Précision sémantique** : comprend mieux les reformulations et les synonymes.
- **Amélioration significative de la pertinence** par rapport au TF-IDF seul.

## Inconvénients

- **Coût computationnel** : plus lent que le TF-IDF (quelques secondes par requête pour 30 candidats).
- Nécessite un modèle pré-entraîné (téléchargement automatique).

## Optimisation

Le chargement du cross-encoder peut prendre plusieurs secondes. Pour éviter de le recharger à chaque requête, nous utilisons le décorateur `@lru_cache` sur la fonction `get_cross_encoder()`, qui met le modèle en cache en mémoire.

## Paramétrage

- `top-k` : nombre de documents envoyés au reranking (défaut : 30).
- Le reranking peut être activé ou désactivé via l'option `--rerank` (ligne de commande) ou une case à cocher dans l'interface Streamlit.