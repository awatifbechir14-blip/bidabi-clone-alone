# Clone → Adapt → Create : jeu de données OpenFoodFacts, ResNet-18 et versionnement DVC (cours BIDABI)

> Travail de **Awatif Bechir Youssouf** dans le cours **Big Data and Business Intelligence** (Master BIDABI, Université Sorbonne Paris Nord), à partir du projet modèle de l'enseignant.

## Le code de départ (modèle du cours)

Le dépôt part du projet modèle fourni par l'enseignant, M. El-Nouty (dépôt « Clone → Adapt → Create »). Les scripts de `src/` en viennent et ne sont pas présentés ici comme une création personnelle :

| Fichier | Rôle |
|---|---|
| `src/data_loader.py` | Collecte de produits depuis l'API **OpenFoodFacts** (nouvelles tentatives automatiques, pagination, filtrage des produits valides, export CSV) |
| `src/asyscrapper.py` | Version **asynchrone** de la collecte (`asyncio`, `aiohttp`), requêtes et téléchargements d'images en parallèle |
| `src/classificator.py` | Classification d'images par **fine-tuning complet de ResNet-18** (poids ImageNet, MixUp, évaluation avec matrice de confusion, courbes ROC, t-SNE et UMAP) |

## Ma contribution

Mon travail porte sur l'adaptation du projet et sur la reproductibilité, avec la démarche **DVC** (Data Version Control) :

- mise à jour de l'environnement (Python 3.12) et des dépendances ;
- collecte de données pour plusieurs catégories de produits ;
- initialisation de DVC et mise du jeu de données brut sous DVC (`data/raw.dvc`), avec un remote DVC local ;
- ajout du modèle entraîné `best_model_resnet18_finetuned.pth` sous DVC (`best_model_resnet18_finetuned.pth.dvc`) ;
- ajustements du script de collecte asynchrone et du script d'entraînement, et mise en place d'un pipeline d'entraînement reproductible (« Version 3.0 »).

Le dataset et les poids ne sont pas stockés dans Git : le dépôt n'en garde que les références DVC, ce qui garde l'historique léger. Pour les récupérer, il faut le remote DVC.

## Lancer le code

```bash
pip install -r requirements.txt
python src/data_loader.py     # collecte synchrone OpenFoodFacts
python src/asyscrapper.py     # collecte asynchrone et images
python src/classificator.py   # entraînement et évaluation de ResNet-18
```

## Outils

`Python` · `PyTorch` · `DVC` · `scikit-learn` · `matplotlib` · `seaborn` · `requests` · `aiohttp`
