# FAQ et dépannage

## Questions fréquentes

### Le prétraitement est-il obligatoire ?

Oui, il est nécessaire pour nettoyer le bruit Wikipédia et améliorer la qualité des résultats. Cependant, les résultats sont mis en cache dans `preprocessed_data.pkl`, donc vous n'avez pas à le refaire à chaque exécution.

### Puis-je utiliser un autre modèle de cross-encoder ?

Oui, vous pouvez modifier le nom du modèle dans le code (par exemple, `cross-encoder/ms-marco-MiniLM-L12-v2` pour un modèle plus grand et plus précis, mais plus lent).

### Combien de temps prend l'évaluation complète ?

Avec le reranking activé, l'évaluation sur 50 requêtes peut prendre environ **1 à 2 minutes**. Sans reranking, elle est beaucoup plus rapide (quelques secondes).

### Comment ajouter de nouveaux documents au corpus ?

Placez les nouveaux fichiers `.txt` dans le répertoire `wiki_split_extract_2k/`, puis forcez le prétraitement et le recalcul du TF-IDF avec les options `--force-preprocess` et `--force-tfidf`.

## Problèmes courants

### Erreur : « Le modèle spaCy fr_core_news_sm n'est pas trouvé »

Solution : exécutez `python -m spacy download fr_core_news_sm`.

### Erreur : « Le fichier preprocessed_data.pkl est corrompu »

Solution : supprimez le fichier et relancez le prétraitement avec `--force-preprocess`.

### Le reranking est trop lent

Solution : réduisez la valeur de `top-k` (par exemple, à 15 ou 20) ou désactivez le reranking.

### Les scores de similarité sont tous à 0

Cela peut se produire si la requête ne contient que des stop words ou des termes absents du vocabulaire. Essayez avec une requête plus spécifique.

## Support

Pour toute question, veuillez ouvrir une issue sur le dépôt GitHub :  
[https://github.com/Bakame1/ET5_NLP_Project_IR/issues](https://github.com/Bakame1/ET5_NLP_Project_IR/issues)