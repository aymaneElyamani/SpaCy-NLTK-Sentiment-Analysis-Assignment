# Analyse de sentiments de critiques de films (spaCy, NLTK, Naive Bayes)

Projet NLP complet sur le jeu de données IMDb : exploration, prétraitement linguistique comparé (**spaCy** vs **NLTK** vs conservation des négations), extraction de caractéristiques et classification par **Naive Bayes multinomial**.

## Architecture du projet

```text
imdb_sentiment_project/
├── data/                        # Dataset brut IMDb (téléchargé automatiquement, ignoré par Git)
│   └── .gitkeep
├── notebooks/
│   └── sentiment_analysis.ipynb # Notebook principal : code, sorties et explications (Q1 à Q27)
├── outputs/
│   ├── imdb_nlp_analysis.xlsx   # Dataset enrichi : feuilles train (5 000) et test (2 000)
│   └── results_table.csv        # Tableau récapitulatif des performances des modèles
├── figures/
│   ├── plots/                   # Graphiques exploratoires et matrices de confusion
│   │   ├── plot_means.png
│   │   ├── plot_length_distribution.png
│   │   ├── confusion_baseline.png
│   │   └── confusion_all.png
│   └── displacy/                # Visualisations syntaxiques et entités nommées (displaCy)
│       ├── displacy_dependency.svg
│       ├── displacy_dependency.png
│       ├── displacy_entities.html
│       └── displacy_entities.png
├── reports/
│   ├── report.docx              # Rapport (version éditable)
│   └── report.pdf               # Rapport (version PDF)
├── .gitignore
├── README.md
└── requirements.txt
```

## Prérequis

- Python **3.10 à 3.13** (testé avec 3.12 et 3.13)
- Connexion internet au premier lancement
- Environ 500 Mo d'espace disque libre et 4 Go de RAM

## Installation

Ouvrez un terminal **à la racine du projet**.

Windows (PowerShell) :

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Si PowerShell refuse l'activation : `Set-ExecutionPolicy -Scope Process RemoteSigned`, puis recommencez.

macOS / Linux :

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Les ressources NLTK (`punkt_tab`, `averaged_perceptron_tagger_eng`, `stopwords`, `wordnet`) sont téléchargées automatiquement par le notebook.

## Dataset

- Source : IMDb Large Movie Review Dataset (Maas et al., 2011), <https://ai.stanford.edu/~amaas/data/sentiment/>
- Archive : <https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz> (environ 80 Mo)
- SHA-256 : `c40f74a18d3b61f90feba1e17730e0d38e8b97c05fde7008942e91923d1658fe`

**Automatique :** le notebook télécharge, vérifie et extrait l'archive dans `data/aclImdb`. Le dossier `data/` est exclu de Git via `.gitignore`.

**Manuel (si le téléchargement échoue) :** téléchargez l'archive avec le navigateur, placez-la dans `data/` et extrayez-la :

```bash
tar -xzf data/aclImdb_v1.tar.gz -C data
```

Structure attendue : `data/aclImdb/train/{pos,neg}` et `data/aclImdb/test/{pos,neg}`.

## Lancer le projet

Le notebook résout automatiquement les chemins depuis la racine du projet, qu'il soit lancé depuis la racine ou depuis `notebooks/`.

Avec interface Jupyter :

```bash
jupyter notebook notebooks/sentiment_analysis.ipynb
```

Puis **Run > Restart Kernel and Run All Cells**.

Sans interface (ligne de commande) :

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 notebooks/sentiment_analysis.ipynb
```

L'exécution recrée `outputs/imdb_nlp_analysis.xlsx`, `outputs/results_table.csv`, les graphiques dans `figures/plots/` et les exports `SVG`/`HTML` dans `figures/displacy/` (les captures PNG de displaCy utilisées dans le rapport ne sont pas recréées).

## Reproductibilité

- Graine aléatoire : **42**
- Échantillon : 2 500 critiques par classe (`train`), 1 000 par classe (`test`), à partir des listes de fichiers triées
- Versions initiales testées : spaCy 3.8.21, en_core_web_sm 3.8.0, NLTK 3.10.4, scikit-learn 1.9.1, pandas 3.0.5
- Re-exécuté avec succès sur : Python 3.12.10, spaCy 3.8.21, en_core_web_sm 3.8.0, NLTK 3.10.4, scikit-learn 1.5.2, pandas 3.1.2

## Résultats (jeu de test)

| Prétraitement | Vocabulaire | Accuracy | Précision | Rappel | F1 |
|---|---:|---:|---:|---:|---:|
| Contrôle : texte original sans `<br />` | 72 024 | 0,8395 | 0,8678 | 0,8010 | 0,8331 |
| Texte original (baseline) | 72 772 | 0,8370 | 0,8616 | 0,8030 | 0,8313 |
| Lemmes spaCy | 65 760 | 0,8360 | 0,8613 | 0,8010 | 0,8301 |
| Stems NLTK (Porter) | 66 415 | 0,8305 | 0,8596 | 0,7900 | 0,8233 |
| Sans stopwords (négations conservées) | 33 222 | 0,8200 | 0,8478 | 0,7800 | 0,8125 |

### Aperçu des résultats

![Matrices de confusion de tous les modèles](figures/plots/confusion_all.png)

## Publier sur GitHub

```bash
git init
git add .
git commit -m "Initial commit: IMDb sentiment analysis project"
git branch -M main
git remote add origin https://github.com/<votre-utilisateur>/<votre-depot>.git
git push -u origin main
```

Grâce à `.gitignore`, les fichiers lourds du dataset (`data/aclImdb` et `aclImdb_v1.tar.gz`) ne sont pas envoyés sur GitHub.

## Problèmes fréquents

- `OSError: Can't find model 'en_core_web_sm'` : relancez `python -m spacy download en_core_web_sm` dans l'environnement activé.
- `LookupError` de NLTK : exécutez `python -m nltk.downloader punkt_tab averaged_perceptron_tagger_eng stopwords wordnet`.
- `PermissionError` sur le fichier Excel : fermez `outputs/imdb_nlp_analysis.xlsx` avant de relancer le notebook.
