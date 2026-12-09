# Prétraitement des données

Le prétraitement est une étape cruciale pour améliorer la qualité des résultats de recherche. Il consiste à nettoyer le texte brut, à le tokeniser et à le normaliser.

## Objectifs

- Supprimer le bruit spécifique à Wikipédia (bandeaux, avertissements, etc.).
- Réduire la dimensionnalité en éliminant les mots vides (stop words).
- Normaliser les formes fléchies via la lemmatisation.
- Accélérer les calculs ultérieurs.

## Étapes du prétraitement

### 1. Suppression du bruit Wikipédia

De nombreux articles contiennent des bandeaux tels que :
- « Cet article doit être recyclé »
- « Cet article ne cite pas suffisamment ses sources »
- « Votre aide est la bienvenue »

Ces phrases sont détectées par des **expressions régulières** et supprimées. Cela peut réduire la taille du texte de **50 %** dans certains cas, tout en éliminant les informations non pertinentes.

### 2. Suppression des stop words

Les stop words sont des mots très fréquents (le, la, les, de, etc.) qui n'apportent pas de sens sémantique. Nous utilisons la liste de **507 stop words français** fournie par **spaCy**.

Exemple :
- Phrase originale : « Le chat dort sur le canapé »
- Après suppression : « chat dort canapé »

### 3. Tokenisation et lemmatisation avec spaCy

- **Tokenisation** : découpage du texte en unités significatives (tokens), en tenant compte des contractions (par exemple, « j'ai » → « je », « ai »).
- **Lemmatisation contextuelle** : réduction de chaque mot à sa forme de base (lemme) en fonction de son contexte grammatical. Par exemple, « allait » → « aller », « meilleurs » → « bon ».
- **Analyse morphologique** : identification de la nature grammaticale (verbe, nom, adjectif, etc.) et des caractéristiques (temps, genre, nombre).

### 4. Filtrage multi-critères

- Suppression de la ponctuation.
- Suppression des espaces et sauts de ligne.
- Filtrage des nombres (optionnel, peut nuire à la précision dans certains cas).

### 5. Mise en cache avec Pickle

Le prétraitement des 2000 documents prend environ **3 minutes**. Pour éviter de répéter ce calcul à chaque exécution, les données prétraitées sont sérialisées dans `preprocessed_data.pkl` grâce au module `pickle`. Les exécutions suivantes ne prennent que quelques secondes.

## Exemple de prétraitement

**Texte original (extrait de wiki_000612.txt) :**
> Régime parlementaire  Cet article doit être recyclé ( octobre 2021 ) .  Une réorganisation et une clarification du contenu paraissent nécessaires .  Améliorez-le , discutez des points à améliorer ou précisez les sections à recycler en utilisant { { section à recycler } } .  Cet article ne cite pas suffisamment ses sources ( septembre 2016 ) .  Si vous disposez d' ouvrages ou d' articles de référence ou si vous connaissez des sites web de qualité traitant du thème abordé ici ,  merci de compléter l' article en donnant les références utiles à sa vérifiabilité et en les liant à la section « Notes et références »  En pratique : Quelles sources sont attendues ?  Comment ajouter mes sources ?  Les régimes parlementaires sont des régimes politiques constitutionnels caractérisés par l' équilibre entre les pouvoirs du cabinet min  istériel et ceux du gouvernement .  Le cabinet est politiquement et collectivement responsable devant le parlement ou l' une des chambres du parlement en contrepartie de q  uoi , le cabinet peut généralement dissoudre le parlement .  Le régime présidentiel , qui s' en distingue , se caractérise au contraire par la séparation des pouvoirs et donc l' absence de respons  abilité du cabinet devant le parlement et de droit de dissolution du parlement par le pouvoir exécutif .

**Après suppression du bruit Wikipédia :**
> Régime parlementaire  Les régimes parlementaires sont des régimes politiques constitutionnels caractérisés par l' équilibre entre les pouvoirs du cabinet min  istériel et ceux du parlement .  Le cabinet est politiquement et collectivement responsable devant le parlement ou l' une des chambres du parlement en contrepartie de q  uoi , le cabinet peut généralement dissoudre le parlement .  Le régime présidentiel , qui s' en distingue , se caractérise au contraire par la séparation des pouvoirs et donc l' absence de respons  abilité du cabinet devant le parlement et de droit de dissolution du parlement par le pouvoir exécutif .

**Tokens prétraités (lemmes) :**
> `['régime', 'parlementaire', 'régime', 'parlementaire', 'régime', 'politique', 'constitutionnel', 'caractériser', 'équilibre', 'entrer', 'pouvoir', 'cabinet', 'ministériel', 'parlement', 'cabinet', 'politiquement', 'collectivement', 'responsable', 'parlement', 'chambre', 'parlement', 'contrepartie', 'cabinet', 'pouvoir', 'généralement', 'dissoudre', 'parlement', 'régime', 'présidentiel', 'distingue', 'caractériser', 'contraire', 'séparation', 'pouvoir', 'absence', 'responsabilité', 'cabinet', 'parlement', 'droit', 'dissolution', 'parlement', 'pouvoir', 'exécuté']`

## Fichiers concernés

- `preprocessing_all_text.py` : implémentation du prétraitement.
- `preprocess.py` : script exécutable pour lancer le prétraitement seul.