# Détection de falsification de cartes PAN

Application Flask qui compare l'image d'une carte PAN (carte fiscale indienne) à une image de référence et signale les différences.

Projet d'apprentissage réalisé à partir d'un tutoriel Pianalytix.

## Principe

1. Les deux images sont mises à la même taille et converties en niveaux de gris.
2. Leur similarité structurelle (SSIM) est calculée avec scikit-image.
3. Les zones différentes sont encadrées avec OpenCV, et l'application affiche le pourcentage de similarité.

## Lancer l'application

Versions d'origine du projet : Python 3.6 à 3.8.

```bash
pip install -r requirements.txt
python app.py
```

Ouvrir http://127.0.0.1:5000 et envoyer une image du dossier `sample_data/`.

## Limites

- La comparaison se fait avec une seule image de référence : ce n'est pas un contrôle d'authenticité.
- Les valeurs de `config.py` sont des exemples du tutoriel, à ne pas utiliser en production.
