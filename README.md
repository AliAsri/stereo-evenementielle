# Prototype : détection de mouvement par stéréo événementielle (DSEC)

Prototype exploratoire réalisé pendant mon Master Big Data & IA (Université Ibn Tofail, 2026), avant le PFE final.
**La version aboutie du projet est ici : [event-camera-moving-object-detection](https://github.com/AliAsri/event-camera-moving-object-detection)**
(détection d'objets mobiles sur DSEC-MOD, test officiel figé, 974 tests automatisés).

## Ce que fait ce prototype

Sur un extrait enregistré du jeu de données DSEC (caméras événementielles stéréo), le démonstrateur CPU :

1. construit des fenêtres d'événements causales (50 ms, pas de 20 ms) et estime le mouvement dominant de la caméra ;
2. calcule la disparité stéréo puis la profondeur à partir de la calibration ;
3. ajoute un contexte YOLO (personne, voiture) et une position XYZ échantillonnée sur la surface de chaque détection ;
4. classe chaque détection en « mobile estimé », « immobile estimé » ou « indéterminé », avec abstention quand la
   profondeur ou la pose sont incertaines.

## Résultats du rejeu de référence (22 octobre 2026)

| Élément | Résultat |
|---|---|
| Décisions sur 18 détections | 2 mobiles estimées, 2 immobiles estimées, 14 indéterminées |
| Surfaces XYZ | 13 estimations, 2 abstentions (couches ambiguës), 3 profondeurs insuffisantes |
| Temps de calcul médian (CPU) | environ 109 ms jusqu'au mouvement, 231 ms pour le parcours complet |
| Contrôles logiciels | 391 tests, 129 fichiers Python vérifiés |

## Limites

- La décision mobile/immobile dépend du modèle de mouvement rigide dominant : ce n'est pas une mobilité physique validée.
- Le temps réel n'est pas atteint (toutes les sorties dépassent un budget de 20 ms).
- L'extrait provient du jeu d'entraînement ; les comptes sont des occurrences sur un petit extrait, pas une précision
  ou un rappel indépendants.
- XYZ est un point de surface échantillonné, pas le centre ni la trajectoire 3D de l'objet.

Ces limites ont orienté le PFE final vers une évaluation quantitative sur DSEC-MOD avec un protocole train/validation/test.

## Contenu du dépôt

- `src/` : lecture des événements, représentations, stéréo, profondeur, mouvement, association de surface et décisions.
- `tests/` : tests automatisés (pytest).
- `scripts/` : démonstration intégrée, contrôles du projet, audits de jeux de données et benchmarks.
- `configs/`, `notebooks/` : configurations et notebook YOLO (Colab).
- `docs/` : documentation technique ([vue d'ensemble](docs/00_PROJECT_OVERVIEW.md), [limites](docs/15_LIMITATIONS.md),
  [résultats](docs/13_RESULTS.md)).

Les données DSEC, les poids YOLO et les résultats générés ne sont pas versionnés : cloner le dépôt ne fournit pas la démonstration.

## Vérifier le code

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-inspection-lock.txt
.\.venv\Scripts\python.exe scripts/check_project.py --output outputs/checks/initial
```

## Stack

Python · NumPy · h5py / hdf5plugin · OpenCV · Ultralytics YOLO · pytest

## Auteur

Mohamed-Ali ASRI — [LinkedIn](https://linkedin.com/in/mohamed-ali-asri) · [GitHub](https://github.com/AliAsri)
