# Évaluation

Nous évaluons les performances du moteur de recherche en utilisant le **paradigme de Cranfield** : un ensemble de requêtes avec un document pertinent unique (ground truth) est utilisé pour calculer des métriques quantitatives.

## Jeu de données d'évaluation

Le fichier `requetes.jsonl` contient **50 requêtes**, chacune associée au document Wikipédia censé être retourné. Exemple :

```json
{"Answer file": "wiki_042186.txt", "Queries": ["course à pied", "trail"]}
```

Cela signifie que pour les requêtes « course à pied » et « trail », le document attendu est `wiki_042186.txt`.

## Métriques implémentées

### Précision@k (P@k)

Proportion de documents pertinents parmi les \(k\) premiers résultats. Comme il n'y a qu'un seul document pertinent par requête, P@k vaut 1 si le document est dans le top \(k\), 0 sinon. P@1 est particulièrement importante.

### Rappel@k (R@k)

Proportion de documents pertinents trouvés dans les \(k\) premiers résultats. Avec un seul document pertinent, R@k vaut 1 si le document est dans le top \(k\), 0 sinon.

### Mean Reciprocal Rank (MRR)

Moyenne sur toutes les requêtes de l'inverse du rang du premier document pertinent. Un MRR de 1.0 signifie que le document pertinent est toujours retourné en première position. Cette métrique est particulièrement adaptée à notre cas (un seul document pertinent par requête).

### Mean Average Precision (MAP)

Moyenne des Average Precision (AP) sur l'ensemble des requêtes. Très proche du MRR dans notre cas, mais prend en compte l'ordre des documents.

## Résultats obtenus

| Métrique | Valeur |
|----------|--------|
| MRR | 0.9621 |
| MAP | 0.9621 |
| P@1 | 0.9592 |
| P@5 | 0.1918 |
| R@5 | 0.9592 |
| R@10 | 0.9796 |

### Interprétation

- **MRR et MAP** de 0.9621 indiquent une excellente performance globale.
- **P@1** de 0.9592 : le document pertinent est trouvé en première position dans près de 96 % des cas.
- **P@5** plus faible (0.1918) : normale, car avec un seul document pertinent, la précision diminue mécaniquement lorsque \(k\) augmente.
- **R@5** et **R@10** élevés : le document pertinent est presque toujours dans le top 5 ou top 10.

## Implémentation

Les métriques sont implémentées dans `evaluation.py`. L'évaluation peut être lancée via l'interface Streamlit ou en ligne de commande avec `pipeline.py`.