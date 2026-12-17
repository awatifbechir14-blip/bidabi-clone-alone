# Fine-tuning de ResNet-18 et collecte OpenFoodFacts, avec versionnement DVC

> Projet du cours BIDABI (Master BIDABI, Université Sorbonne Paris Nord).

## Contexte

Travail réalisé dans le cadre du cours **Big Data and Business Intelligence** du Master BIDABI (Université Sorbonne Paris Nord), autour de l'exercice « Clone → Adapt → Create » : reprendre un projet open source, l'adapter, constituer un jeu de données d'images, puis l'intégrer à un pipeline de machine learning.

## Ce que contient le dépôt

| Fichier | Rôle |
|---|---|
| `src/data_loader.py` | Collecte de produits depuis l'API **OpenFoodFacts** : session HTTP avec nouvelles tentatives automatiques (5 essais, délai croissant), pagination, filtrage des produits valides (identifiant, nom, catégories et image disponible), export CSV. Catégorie par défaut : `champagnes`, objectif de 180 produits |
| `src/asyscrapper.py` | Version **asynchrone** de la collecte (`asyncio`, `aiohttp`) : requêtes API et téléchargements d'images en parallèle (10 simultanés au maximum pour chacun). Catégorie par défaut : `sugar`, objectif de 180 produits |
| `src/classificator.py` | Classification d'images par **fine-tuning complet de ResNet-18** (poids ImageNet) : tête de classification avec dropout de 0,4, augmentations de données, MixUp, optimiseur Adam, planificateur cosinus sur 20 époques, séparation 60 % / 20 % / 20 % en entraînement, validation et test |

Le script de classification produit une évaluation étendue : rapport de classification, matrice de confusion, courbes ROC, projections **t-SNE** et **UMAP** (facultative) et repérage des échantillons les plus difficiles. Il attend un dossier d'images rangées par classe (`ImageFolder`), indiqué par la constante `DATA_DIR` (par défaut `./Flipkart/Sorted/`).

## Lancer le code

```bash
pip install -r requirements.txt
python src/data_loader.py     # collecte synchrone OpenFoodFacts
python src/asyscrapper.py     # collecte asynchrone et images
python src/classificator.py   # entraînement et évaluation de ResNet-18
```

## Outils

`Python` · `PyTorch` · `torchvision` · `scikit-learn` · `matplotlib` · `seaborn` · `requests` · `aiohttp` · `asyncio`

## Versionnement avec DVC

Le dépôt applique la démarche **DVC** (Data Version Control) : le jeu de données brut (`data/raw.dvc`) et les poids du modèle entraîné (`best_model_resnet18_finetuned.pth.dvc`) sont référencés par des fichiers `.dvc` plutôt que stockés dans Git, avec un remote DVC local. L'historique Git reste léger et les expériences sont reproductibles. Les données et poids eux-mêmes ne sont pas publiés ici ; pour les récupérer, il faut le remote DVC.
