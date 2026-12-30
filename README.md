# Analyse de sentiments de critiques de films

[![Python](https://img.shields.io/badge/Python-3.10%20--%203.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![spaCy](https://img.shields.io/badge/spaCy-3.8-09A3D5?logo=spacy&logoColor=white)](https://spacy.io/)
[![NLTK](https://img.shields.io/badge/NLTK-3.10-1F6E34)](https://www.nltk.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

> Projet académique de traitement automatique du langage naturel appliqué à la classification de critiques de films du corpus IMDb. L'étude compare plusieurs méthodes de prétraitement avec spaCy et NLTK, puis évalue des classificateurs Naive Bayes multinomial.

---

## Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Architecture](#architecture)
- [Jeu de données](#jeu-de-données)
- [Méthodologie](#méthodologie)
- [Installation](#installation)
- [Exécution](#exécution)
- [Résultats](#résultats)
- [Livrables](#livrables)
- [Reproductibilité](#reproductibilité)
- [Dépannage](#dépannage)

## Vue d'ensemble

Ce dépôt présente une chaîne NLP complète :

1. chargement et exploration des critiques IMDb ;
2. analyse linguistique avec spaCy et NLTK ;
3. construction de différentes représentations textuelles ;
4. entraînement de modèles de classification ;
5. comparaison quantitative des performances ;
6. analyse des erreurs et recommandation finale.

Le notebook principal contient **27 étapes numérotées** couvrant l'importation des données, le prétraitement, l'export Excel, la visualisation displaCy et la classification.

## Architecture

```text
Critiques IMDb
      │
      ▼
Prétraitement linguistique
      ├── Texte original
      ├── Lemmes spaCy
      ├── Stems NLTK Porter
      └── Suppression des mots vides
      │
      ▼
CountVectorizer
Unigrammes + bigrammes
      │
      ▼
Naive Bayes multinomial
      │
      ▼
Accuracy · Précision · Rappel · F1
```

### Technologies utilisées

| Domaine | Technologie |
|---|---|
| Langage | Python |
| NLP | spaCy, NLTK |
| Machine Learning | scikit-learn |
| Analyse de données | pandas |
| Export Excel | openpyxl |
| Visualisation | matplotlib, seaborn, displaCy |
| Développement interactif | Jupyter Notebook |

## Jeu de données

Le projet utilise l'ensemble **IMDb Large Movie Review Dataset** (Maas et al., 2011).

| Élément | Valeur |
|---|---:|
| Source | Stanford AI — IMDb Movie Reviews |
| Critiques d'entraînement | 5 000 |
| Critiques de test | 2 000 |
| Répartition | 50 % positives / 50 % négatives |
| Graine aléatoire | 42 |

- Source : [IMDb Sentiment Dataset](https://ai.stanford.edu/~amaas/data/sentiment/)
- Archive : `aclImdb_v1.tar.gz`
- Taille approximative : 80 Mo

Le notebook télécharge automatiquement l'archive, vérifie son empreinte SHA-256 puis extrait les données dans `data/aclImdb`.

```text
data/aclImdb/
├── train/
│   ├── pos/
│   └── neg/
└── test/
    ├── pos/
    └── neg/
```

Le dataset brut est exclu du suivi Git par `.gitignore`.

## Méthodologie

### Analyse linguistique

- spaCy : tokenisation, segmentation des phrases, étiquetage grammatical, lemmatisation, noms d'entités et dépendances syntaxiques ;
- NLTK : tokenisation, étiquetage grammatical, stemming Porter, lemmatisation WordNet et mots vides ;
- conservation des négations lors de la suppression des mots vides.

### Prétraitement

Plusieurs variantes sont comparées :

| Variante | Description |
|---|---|
| Texte original | Critique complète sans transformation linguistique |
| Contrôle HTML | Suppression des balises `<br />` |
| Lemmes spaCy | Remplacement des mots par leur forme lemmatisée |
| Stems NLTK | Application du stemmer Porter |
| Stopwords | Suppression des mots vides, négations conservées |

### Modèle

Les caractéristiques sont produites avec un `CountVectorizer` :

```python
CountVectorizer(
    lowercase=True,
    min_df=3,
    max_df=0.9,
    ngram_range=(1, 2)
)
```

Le modèle de prédiction est un **Multinomial Naive Bayes**. Les performances sont mesurées sur un jeu de test indépendant, avec une validation croisée stratifiée à 5 plis pour le F1-score.

## Installation

### Prérequis

- Python 3.10 à 3.13
- Jupyter Notebook
- Connexion Internet lors du premier lancement
- 4 Go de mémoire vive recommandés

### Windows — PowerShell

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

Les ressources NLTK suivantes sont téléchargées automatiquement lorsqu'elles sont absentes : `punkt_tab`, `averaged_perceptron_tagger_eng`, `stopwords` et `wordnet`.

## Exécution

Depuis la racine du projet :

```bash
jupyter notebook notebooks/sentiment_analysis.ipynb
```

Dans Jupyter, sélectionner :

```text
Kernel > Restart Kernel and Run All Cells
```

Exécution automatisée en ligne de commande :

```bash
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.timeout=1800 \
  notebooks/sentiment_analysis.ipynb
```

Sur Windows PowerShell, la commande peut être utilisée avec les mêmes backslashes. Dans l'invite de commandes Windows, remplacer `\` par `^`.

## Résultats

Résultats obtenus sur les 2 000 critiques de l'échantillon de test :

| Prétraitement | Taille du vocabulaire | Accuracy | Précision | Rappel | F1 |
|---|---:|---:|---:|---:|---:|
| Texte original sans balises `<br />` | 72 024 | **0,8395** | **0,8678** | 0,8010 | **0,8331** |
| Texte original | 72 772 | 0,8370 | 0,8616 | **0,8030** | 0,8313 |
| Lemmes spaCy | 65 760 | 0,8360 | 0,8613 | 0,8010 | 0,8301 |
| Stems NLTK Porter | 66 415 | 0,8305 | 0,8596 | 0,7900 | 0,8233 |
| Stopwords retirés | 33 222 | 0,8200 | 0,8478 | 0,7800 | 0,8125 |

### Interprétation

Le nettoyage léger des balises HTML fournit la meilleure accuracy et le meilleur score F1. Le texte original reste très proche, tandis que les lemmes spaCy et les stems Porter ne produisent pas de gain suffisant pour compenser leur coût de calcul.

La suppression des mots vides réduit le vocabulaire de près de moitié, mais dégrade la précision, le rappel et le F1-score. Cette variante n'est donc pas retenue comme solution principale.

![Matrices de confusion des modèles](figures/plots/confusion_all.png)

## Livrables

| Livrable | Description |
|---|---|
| [`notebooks/sentiment_analysis.ipynb`](notebooks/sentiment_analysis.ipynb) | Notebook complet : exploration, NLP, modèles et conclusion |
| [`outputs/imdb_nlp_analysis.xlsx`](outputs/imdb_nlp_analysis.xlsx) | Dataset enrichi avec les informations linguistiques |
| [`outputs/results_table.csv`](outputs/results_table.csv) | Résultats détaillés des stratégies testées |
| [`figures/plots/`](figures/plots/) | Graphiques exploratoires et matrices de confusion |
| [`figures/displacy/`](figures/displacy/) | Visualisations syntaxiques et entités nommées |
| [`reports/report.pdf`](reports/report.pdf) | Rapport académique final |
| [`reports/report.docx`](reports/report.docx) | Rapport Word éditable |

## Reproductibilité

- Graine aléatoire : `42`
- 2 500 critiques par classe pour l'entraînement
- 1 000 critiques par classe pour le test
- Ordre déterministe des fichiers du dataset
- Validation croisée stratifiée à 5 plis
- Sorties et graphiques régénérés automatiquement

Versions utilisées lors de la validation :

| Composant | Version |
|---|---:|
| Python | 3.12.10 |
| spaCy | 3.8.21 |
| Modèle spaCy | en_core_web_sm 3.8.0 |
| NLTK | 3.10.4 |
| scikit-learn | 1.5.2 |
| pandas | 3.1.2 |

## Dépannage

### Modèle spaCy introuvable

```text
OSError: Can't find model 'en_core_web_sm'
```

Installer le modèle dans l'environnement actif :

```bash
python -m spacy download en_core_web_sm
```

### Ressources NLTK absentes

```bash
python -m nltk.downloader punkt_tab averaged_perceptron_tagger_eng stopwords wordnet
```

### Fichier Excel verrouillé

Fermer `outputs/imdb_nlp_analysis.xlsx` avant de relancer le notebook. Sur Windows, Excel peut empêcher l'écriture dans un fichier déjà ouvert.

## Auteur

**Aymane Elyamani**

[GitHub](https://github.com/aymaneElyamani) · [Dépôt du projet](https://github.com/aymaneElyamani/SpaCy-NLTK-Sentiment-Analysis-Assignment)
