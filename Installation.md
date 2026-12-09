# Installation

## Prérequis

- **Python 3.8 ou supérieur**.
- Un environnement virtuel (recommandé).
- Les dépendances listées dans `requirements.txt`.

## Étapes d'installation

1. **Cloner le dépôt** (si ce n'est pas déjà fait) :
   ```bash
   git clone https://github.com/Bakame1/ET5_NLP_Project_IR.git
   cd ET5_NLP_Project_IR
   ```

2. **Créer et activer un environnement virtuel** :
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   # source .venv/bin/activate  # Linux / macOS
   ```

3. **Installer les dépendances** :
   ```bash
   pip install -r requirements.txt
   ```

4. **Télécharger le modèle spaCy français** :
   ```bash
   python -m spacy download fr_core_news_sm
   ```

## Vérification de l'installation

Vous pouvez vérifier que tout est correctement installé en lançant :
```bash
python -c "import spacy; import sentence_transformers; import streamlit; print('OK')"
```

Si aucune erreur ne s'affiche, l'installation est réussie.

## Notes

- Le projet utilise le modèle `cross-encoder/ms-marco-MiniLM-L-6-v2` de la bibliothèque `sentence-transformers`. Il sera téléchargé automatiquement lors de la première utilisation.
- Le prétraitement des 2000 documents peut prendre environ **3 minutes** la première fois. Les résultats sont mis en cache dans `preprocessed_data.pkl` pour les exécutions suivantes.