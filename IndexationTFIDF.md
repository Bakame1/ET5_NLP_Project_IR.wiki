# Indexation et TF-IDF

L'indexation consiste à mapper chaque document à la liste des tokens qu'il contient, puis à construire un **index inversé** pour accélérer les recherches. Le modèle **TF-IDF** (Term Frequency-Inverse Document Frequency) est ensuite utilisé pour pondérer l'importance des termes.

## Index inversé

Un index inversé associe chaque token à la liste des documents qui le contiennent. Lors d'une requête, seuls les documents contenant au moins un terme de la requête sont considérés, ce qui réduit considérablement le nombre de calculs de similarité.

**Avantage** : la complexité passe de \(O(n \cdot D \cdot r)\) à \(O(n \cdot D_c \cdot r)\), où \(D_c\) est le nombre de documents candidats (via l'index), \(D\) le nombre total de documents et \(r\) le nombre de requêtes.

L'implémentation se trouve dans le module `index.py` (ou `indexation.py`).

## TF-IDF

Le TF-IDF est une mesure statistique qui évalue l'importance d'un mot dans un document par rapport à l'ensemble du corpus.

### Définition

Pour un terme \(t\) dans un document \(d\) :

- **TF(t, d)** : fréquence du terme dans le document.
  \[
  TF(t, d) = \frac{f_{t,d}}{\sum_{t' \in d} f_{t',d}}
  \]
  où \(f_{t,d}\) est le nombre d'occurrences de \(t\) dans \(d\).

- **IDF(t)** : fréquence documentaire inverse, mesure la rareté du terme.
  \[
  IDF(t) = \log\left(\frac{1 + N}{1 + df(t)}\right)
  \]
  où \(N\) est le nombre total de documents et \(df(t)\) le nombre de documents contenant \(t\).

- **Score TF-IDF** :
  \[
  TF\text{-}IDF(t, d, D) = TF(t, d) \times IDF(t, D)
  \]

### Représentation vectorielle

- Chaque document est transformé en un vecteur dans l'espace des termes, où chaque dimension correspond à un terme du vocabulaire et la valeur est le score TF-IDF.
- La requête est également transformée en vecteur TF-IDF en utilisant les IDF du corpus.

### Similarité cosinus

La similarité entre la requête \(q\) et un document \(d\) est calculée par :
\[
\cos(\theta) = \frac{\vec{q} \cdot \vec{d}}{\|\vec{q}\| \|\vec{d}\|}
\]

Plus la valeur est proche de 1, plus les vecteurs sont similaires. Les documents sont classés par similarité décroissante.

## Avantages du TF-IDF

- Passe d'une recherche booléenne (présence/absence) à une recherche classée par pertinence.
- Efficace et rapide, adapté aux grands corpus.
- Peut être combiné avec l'index inversé pour encore plus de performance.

## Limites

- Ne capture pas la sémantique (par exemple, « roi » et « reine » sont considérés comme des termes différents).
- C'est pourquoi nous ajoutons une étape de **reranking** avec un cross-encoder.