# Détection d'objets fiable et efficace dans les images aériennes

Étude empirique de modèles YOLO légers sur VisDrone2019-DET.

**Statut :** en cours. La conversion et la validation des données sont terminées. L'expérience 1 (YOLOv8n, 640 px) et l'expérience 2 (960 px) sont en cours d'entraînement selon un protocole commun. Seuls des résultats pilotes à 5 époques existent pour l'instant ; voir `results/pilot/`.

## Question de recherche
Comment la résolution d'entrée influence-t-elle la précision, le coût de calcul et les performances par classe d'un détecteur léger sur des images aériennes ?

## Données
VisDrone2019-DET (source officielle : https://github.com/VisDrone/VisDrone-Dataset). Découpages : entraînement 6 471, validation 548, test-dev 1 610. **Le jeu de données n'est pas redistribué ici.** Téléchargez-le depuis la source officielle. Licence : CC BY-SA 3.0, droits d'auteur AISKYEYE, Université de Tianjin.

## Méthode
- Conversion des annotations VisDrone au format YOLO dans `src/dataset.py`, avec contrôles de comptage.
- Les régions ignorées (score = 0) et la catégorie « autres » (11) sont exclues. Un objet de hauteur nulle est exclu et documenté.
- Modèle : YOLOv8n avec poids pré-entraînés, Ultralytics 8.3.0.
- Le jeu test-dev est réservé à l'évaluation finale.

## Reproductibilité
Exécutez `notebooks/01_reliable_aerial_object_detection.ipynb` sur Kaggle avec un GPU T4. Les graines sont fixées (graine 0, options déterministes), mais les noyaux cuDNN peuvent varier légèrement.

## Limites
- Une seule famille de modèles et une seule graine.
- La latence mesure le calcul du modèle seul (entrée synthétique, fp16), pas le traitement de bout en bout.
- Les résultats pilotes sont des essais à 5 époques et ne sont pas définitifs.

## Citation
Voir `CITATION.cff`.

## Licence
Code : MIT (voir `LICENSE`). Données : voir leur licence ci-dessus.
