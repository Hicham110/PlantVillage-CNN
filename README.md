# PlantVillage — Classification de feuilles

Comparaison d’un réseau convolutif personnalisé et de deux configurations d’EfficientNetB2 sur 15 classes de feuilles de tomate, pomme de terre et poivron.

[Ouvrir le notebook dans Google Colab](https://colab.research.google.com/github/Hicham110/PlantVillage-CNN/blob/main/PlantVillage.ipynb)

## Reproduire les expériences

1. Ouvrir le carnet dans Colab, sélectionner un GPU et exécuter les cellules dans l’ordre.
2. Le carnet récupère [PlantVillage sur Kaggle, emmarex/plantdisease](https://www.kaggle.com/datasets/emmarex/plantdisease). Utiliser l’authentification Kaggle proposée si nécessaire.
3. Garder la sauvegarde Drive désactivée ou connecter son propre Drive. Ne publier aucun identifiant.
4. Lancer les entraînements puis les cellules d’évaluation. Les figures de la session initiale restent visibles dans le notebook.

## Protocole

20 638 images, dont 14 446 pour l’entraînement, 3 096 pour la validation et 3 096 pour le test. Les augmentations concernent uniquement l’entraînement. Le CNN utilise quatre blocs de 32, 64, 128 et 256 filtres, une moyenne globale, une couche dense de 128 neurones et une sortie softmax à 15 classes.

| Modèle | Exactitude sur le test | F1 macro |
|---|---:|---:|
| CNN personnalisé | 93,57 % | 91,23 % |
| EfficientNetB2 sans préentraînement | 88,92 % | 88,12 % |
| EfficientNetB2 avec base ImageNet gelée | 81,88 % | 80,38 % |

Ces mesures proviennent du notebook original. La généralisation à des photographies de terrain reste à évaluer. Le jeu complet et les poids générés pendant les entraînements ne sont pas inclus.
