# Pipeline de recherche

Le pipeline de recherche se déroule en plusieurs étapes, de la requête utilisateur à la liste finale de documents classés par pertinence.

## Vue d'ensemble

1. **Prétraitement de la requête** : nettoyage, tokenisation, lemmatisation (mêmes opérations que pour les documents).
2. **Récupération rapide (TF-IDF)** : vectorisation de la requête, calcul de la similarité cosinus avec tous les documents (ou un sous-ensemble via l'index inversé), sélection des `top-k` candidats.
3. **Reranking (optionnel)** : pour chaque paire (requête, document candidat), calcul d'un score de pertinence sémantique avec le cross-encoder, puis tri final.
4. **Affichage** : les `k` documents les plus pertinents sont retournés avec leur score.

## Étape 1 : Prétraitement

La requête est nettoyée et tokenisée de la même manière que les documents d'entraînement. Cela garantit que les termes de la requête correspondent aux termes indexés.

## Étape 2 : Récupération rapide avec TF-IDF

- La requête est transformée en vecteur TF-IDF en utilisant les IDF calculés sur le corpus.
- La similarité cosinus est calculée entre le vecteur de la requête et les vecteurs des documents.
- Les documents sont triés par score décroissant et les `top-k` sont conservés.
- L'index inversé permet de ne considérer que les documents contenant au moins un terme de la requête, réduisant ainsi la complexité.

## Étape 3 : Reranking avec Cross-Encoder

- Les `top-k` documents candidats sont passés au cross-encoder.
- Pour chaque paire (requête, document), le modèle calcule un score de pertinence.
- Les documents sont à nouveau triés selon ces scores.
- Les `k` premiers sont retournés à l'utilisateur.

## Complexité et performances

- **TF-IDF seul** : complexité approximative \(O(n \cdot D_c \cdot r)\) où \(n\) est le nombre de dimensions, \(D_c\) le nombre de documents candidats (via l'index inversé) et \(r\) le nombre de requêtes. Très rapide.
- **TF-IDF + Reranking** : ajoute le coût d'inférence du cross-encoder, de l'ordre de quelques secondes par requête pour 30 candidats.

## Paramètres ajustables

- `k` : nombre de résultats finaux.
- `top-k` : nombre de candidats envoyés au reranking.
- Activation ou désactivation du reranking.