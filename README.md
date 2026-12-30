# Analyse de sentiments sur les critiques IMDb

Projet de traitement automatique du langage naturel (NLP) réalisé avec **spaCy**, **NLTK** et **scikit-learn**. Il analyse des critiques de films du dataset IMDb, compare plusieurs méthodes de prétraitement et entraîne des classificateurs **Naive Bayes multinomial** pour prédire si une critique est positive ou négative.

## Sommaire

- [Objectifs](#objectifs)
- [Fonctionnement du projet](#fonctionnement-du-projet)
- [Structure du dépôt](#structure-du-dépôt)
- [Dataset](#dataset)
- [Installation](#installation)
- [Exécution](#exécution)
- [Résultats](#résultats)
- [Livrables](#livrables)
- [Reproductibilité](#reproductibilité)
- [Problèmes fréquents](#problèmes-fréquents)

## Objectifs

Ce projet traite les questions suivantes :

1. Charger et explorer le jeu de données IMDb.
2. Étudier la qualité du texte et les longueurs des critiques.
3. Comparer la tokenisation, l'étiquetage grammatical, la lemmatisation et l'analyse syntaxique avec spaCy.
4. Comparer les fonctionnalités équivalentes de NLTK.
5. Construire un tableau de données NLP exploitable.
6. Tester plusieurs représentations textuelles et stratégies de prétraitement.
7. Évaluer des modèles de classification et choisir la meilleure approche.

Le notebook contient 27 étapes numérotées, de l'importation des données à la comparaison finale des modèles.

## Fonctionnement du projet

Le flux principal est :

```text
Critiques IMDb
     │
     ▼
Prétraitement et nettoyage
     │
     ├── Texte original
     ├── Lemmes spaCy
     ├── Stems NLTK (Porter)
     └── Suppression des mots vides, négations conservées
     │
     ▼
Vectorisation TF-IDF
     │
     ▼
Naive Bayes multinomial
     │
     ▼
Évaluation : Accuracy, Precision, Recall, F1
```

La vectorisation utilise des unigrammes et bigrammes avec les paramètres `lowercase=True`, `min_df=3`, `max_df=0.9` et `ngram_range=(1, 2)`.

## Structure du dépôt

```text
.
├── data/
│   └── .gitkeep                 # Le dataset IMDb est téléchargé ici
├── notebooks/
│   └── sentiment_analysis.ipynb # Analyse complète et entraînement des modèles
├── outputs/
│   ├── imdb_nlp_analysis.xlsx   # Dataset enrichi
│   └── results_table.csv        # Résultats comparatifs
├── figures/
│   ├── plots/                   # Graphiques et matrices de confusion
│   └── displacy/                # Visualisations syntaxiques spaCy
├── reports/
│   ├── report.docx              # Rapport Word
│   └── report.pdf               # Rapport PDF
├── .gitignore
├── README.md
└── requirements.txt
```

## Dataset

Le projet utilise **IMDb Large Movie Review Dataset** :

- Source : [IMDb Sentiment Dataset](https://ai.stanford.edu/~amaas/data/sentiment/)
- Archive : `aclImdb_v1.tar.gz`
- Taille de l'échantillon d'entraînement : 5 000 critiques, soit 2 500 positives et 2 500 négatives
- Taille de l'échantillon de test : 2 000 critiques, soit 1 000 positives et 1 000 négatives
- Graine aléatoire : `42`

Le notebook télécharge automatiquement l'archive depuis son URL officielle, vérifie son empreinte SHA-256 et extrait les données dans `data/aclImdb`.

Structure attendue après extraction :

```text
data/aclImdb/
├── train/
│   ├── pos/
│   └── neg/
└── test/
    ├── pos/
    └── neg/
```

Le dataset brut est exclu du suivi Git. Il peut donc être téléchargé à nouveau lors de la première exécution.

## Installation

### Prérequis

- Python 3.10 à 3.13
- Jupyter Notebook
- Connexion Internet pour télécharger le dataset et les ressources NLP lors du premier lancement
- Au moins 4 Go de mémoire vive recommandés

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Si PowerShell bloque l'environnement virtuel :

```powershell
Set-ExecutionPolicy -Scope Process RemoteSigned
.venv\Scripts\Activate.ps1
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

Les ressources NLTK utilisées par le notebook sont téléchargées automatiquement lorsqu'elles ne sont pas déjà installées : `punkt_tab`, `averaged_perceptron_tagger_eng`, `stopwords` et `wordnet`.

## Exécution

Depuis la racine du projet, lancer Jupyter avec :

```bash
jupyter notebook notebooks/sentiment_analysis.ipynb
```

Dans Jupyter, choisir **Kernel > Restart Kernel and Run All Cells**.

Le notebook fonctionne aussi lorsqu'il est exécuté depuis la racine ou depuis le dossier `notebooks/`, grâce à la résolution automatique du chemin du projet.

Pour une exécution complète en ligne de commande :

```bash
jupyter nbconvert --to notebook --execute --inplace ^
  --ExecutePreprocessor.timeout=1800 ^
  notebooks/sentiment_analysis.ipynb
```

Sur macOS ou Linux, remplacez `^` par `\`.

## Résultats

Résultats obtenus sur les 2 000 critiques de l'échantillon de test :

| Prétraitement | Taille du vocabulaire | Accuracy | Précision | Rappel | F1 |
|---|---:|---:|---:|---:|---:|
| Contrôle : texte original sans `<br />` | 72 024 | 0,8395 | 0,8678 | 0,8010 | 0,8331 |
| Texte original | 72 772 | 0,8370 | 0,8616 | 0,8030 | 0,8313 |
| Lemmes spaCy | 65 760 | 0,8360 | 0,8613 | 0,8010 | 0,8301 |
| Stems NLTK Porter | 66 415 | 0,8305 | 0,8596 | 0,7900 | 0,8233 |
| Suppression des stopwords | 33 222 | 0,8200 | 0,8478 | 0,7800 | 0,8125 |

Le meilleur résultat est obtenu avec le texte original nettoyé des balises `<br />`. La conservation des négations lors de la suppression des mots vides a été testée, mais cette variante réduit les performances sur cet échantillon.

### Matrices de confusion

![Matrices de confusion des modèles](figures/plots/confusion_all.png)

Les graphiques, le tableau de résultats détaillé et les sorties du notebook sont régénérés automatiquement lors d'une nouvelle exécution.

## Livrables

- `notebooks/sentiment_analysis.ipynb` : analyse, visualisations, modèles et interprétation des erreurs.
- `outputs/imdb_nlp_analysis.xlsx` : dataset enrichi avec les informations linguistiques, les feuilles d'entraînement et de test.
- `outputs/results_table.csv` : métriques quantitatives des différentes stratégies.
- `figures/plots/` : distributions des longueurs, moyennes, matrices de confusion et graphiques comparatifs.
- `figures/displacy/` : visualisations de dépendances syntaxiques et d'entités nommées.
- `reports/report.docx` : rapport éditable.
- `reports/report.pdf` : rapport final au format PDF.

## Reproductibilité

- Échantillonnage déterministe avec la graine `42`.
- Sélection de 2 500 critiques par classe pour l'entraînement.
- Sélection de 1 000 critiques par classe pour le test.
- Validation croisée à 5 plis pour le F1-score.
- Ordre déterministe des fichiers du dataset avant échantillonnage.

Versions utilisées lors de la validation :

| Composant | Version |
|---|---|
| Python | 3.12.10 |
| spaCy | 3.8.21 |
| Modèle spaCy | en_core_web_sm 3.8.0 |
| NLTK | 3.10.4 |
| scikit-learn | 1.5.2 |
| pandas | 3.1.2 |

## Problèmes fréquents

### Modèle spaCy introuvable

```text
OSError: Can't find model 'en_core_web_sm'
```

Installer le modèle dans l'environnement Python actif :

```bash
python -m spacy download en_core_web_sm
```

### Ressources NLTK absentes

Installer manuellement les ressources si le téléchargement automatique échoue :

```bash
python -m nltk.downloader punkt_tab averaged_perceptron_tagger_eng stopwords wordnet
```

### Fichier Excel ouvert

Fermez `outputs/imdb_nlp_analysis.xlsx` avant de relancer le notebook. Sur Windows, Excel peut empêcher le notebook de remplacer ou d'écrire dans le fichier.
