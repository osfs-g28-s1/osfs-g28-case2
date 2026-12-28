# ASTER — Case 2 : réanalyse d’images (EpCAM et viabilité)

Examen final du module *Open Science and Free Software*.

Les données sont simulées, à usage pédagogique.

**CASE 2 · Groupe 28**

## Objectif

L’objectif de ce travail est de réanalyser les images, de comparer les résultats obtenus par les différents laboratoires et d’évaluer l’influence des choix méthodologiques sur la reproductibilité des résultats scientifiques.

## Contributions

Identifiants sans nom ni matricule.

|            |                                                           |
|------------|-----------------------------------------------------------|
| **Membre** | **Contribution**                                          |
| Student1   | Création du dépôt GitHub et mesures IHC (9 images)        |
| Student2   | Mesures IF (3 images) et comptage de viabilité (2 images) |
| Student3   | Nettoyage des données, analyse et graphiques Python       |
| Student4   | README et comparaison des résultats                       |

## Données

|             |            |                                             |
|-------------|------------|---------------------------------------------|
| **Analyse** | **Images** | **Conditions**                              |
| IHC         | 9          | Négatif, positif, traité (3 champs chacune) |
| IF          | 3          | Négatif, positif, traité                    |
| Viabilité   | 2          | Avant, après                                |

## Méthodes

**Logiciel :** Fiji. IHC : ImageJ2 2.18.0/1.54p ; IF et viabilité : ImageJ 1.54g

**Python (Google Colab) :** nettoyage des données avec pandas, comparaison des trois jeux de mesures, tableaux et graphiques avec analysis_starter.ipynb. Bibliothèques : pandas, matplotlib, pathlib.

**Git et GitHub :** suivi des versions (commits, branche de travail, fusion dans main) et publication du dépôt

**Contrôles IHC :** les champs négatifs, sans anticorps primaire, servent à vérifier le marquage non spécifique. Les comparaisons supposent la même méthode et les mêmes paramètres pour les neuf images.

**IHC :** pourcentage de surface DAB (dab_area_pct) après déconvolution H-DAB. Seuil 0–120, image entière

**IF :** intensité moyenne du canal rouge (mean_red), échelle 0–255

**Viabilité :** comptage des objets vivants et morts. Seuil 80–255, taille 0–Infinity, circularité 0–1, objets de bordure exclus.

Viabilité (%) = vivants / (vivants + morts) × 100

## Test d’un choix méthodologique

Effet de la taille minimale de 200 px² (choix de Northbridge) sur VIAB_AFTER.tif, recalculé à partir des aires (Area) de nos exports Fiji obtenus sans filtre :

Le filtre retire 53 objets verts et 18 objets rouges, dont certains de 1 px², trop petits pour être des cellules. Avec 200 px², nous retrouvons les effectifs de Northbridge : ce paramètre explique l’écart entre les deux laboratoires après traitement. Nos résultats principaux, sans filtre, comptent donc probablement du bruit ou des débris. Cette image seule ne valide pas le seuil de 200 px².

|                     |             |           |                   |
|---------------------|-------------|-----------|-------------------|
| **Taille minimale** | **Vivants** | **Morts** | **Viabilité (%)** |
| Aucune              | 81          | 45        | 64,29             |
| 200 px²             | 28          | 27        | 50,91             |

## Preuves

Exports Fiji : dossier results/

## Qualité des données et nettoyage

Source conservée intacte : measurements_raw.csv. Version nettoyée : measurements_clean.csv.

La version nettoyée contient 30 mesures des laboratoires (15 chacun). Le nettoyage fait passer le fichier de 34 à 30 lignes.

|                                                            |                                |
|------------------------------------------------------------|--------------------------------|
| **Problème identifié**                                     | **Traitement**                 |
| 2 doublons                                                 | Copies en double retirées      |
| 1 valeur manquante                                         | Ligne retirée, sans imputation |
| 1 valeur de 140 %, impossible pour une fraction de surface | Ligne retirée                  |

Après nettoyage, Northbridge IHC_NEG_02 et Westhaven IHC_TRT_03 sont absents : ces deux groupes ont n = 2.

## Évaluation FAIR

|                  |                                                                    |                                            |
|------------------|--------------------------------------------------------------------|--------------------------------------------|
| **Principe**     | **Constat sur le dossier**                                         | **Amélioration**                           |
| Facile à trouver | Pas d’identifiant pérenne                                          | Déposer une version sur Zenodo (DOI)       |
| Accessible       | Le dépôt GitHub public donne accès aux fichiers                    | Ajouter une archive pérenne                |
| Interopérable    | Formats CSV et TIFF ; métriques peu décrites                       | Ajouter un dictionnaire des variables      |
| Réutilisable     | Paramètres et provenance incomplets, pas de calibration des pixels | Documenter versions, paramètres et licence |

## Résultats

|                                                 |             |              |              |
|-------------------------------------------------|-------------|--------------|--------------|
| **Mesure**                                      | **Négatif** | **Positif**  | **Traité**   |
| IHC DAB, % (moyenne ± écart-type, n = 3 champs) | 0           | 49,96 ± 1,32 | 21,32 ± 2,94 |
| IF rouge (n = 1 image)                          | 1,58        | 64,05        | 28,81        |

Après traitement, la surface DAB diminue d’environ 57 % et l’intensité rouge d’environ 55 %. La viabilité apparente baisse de 28,2 points.

## Comparaison des analyses

|               |           |           |
|---------------|-----------|-----------|
| **Viabilité** | **Avant** | **Après** |
| Vivants       | 123       | 81        |
| Morts         | 10        | 45        |
| Viabilité (%) | 92,48     | 64,29     |

|                              |                           |                           |                           |
|------------------------------|---------------------------|---------------------------|---------------------------|
| **Analyse**                  | **Northbridge**           | **Westhaven**             | **Notre groupe**          |
| IHC, signal mesuré           | DAB                       | Hématoxyline              | DAB                       |
| IHC, contrôle négatif (%)    | 0,0018 (n = 2)            | 35,61 (n = 3)             | 0 (n = 3)                 |
| IHC, positif → traité (%)    | 55,51 → 30,68 (n = 3 → 3) | 15,48 → 11,80 (n = 3 → 2) | 49,96 → 21,32 (n = 3 → 3) |
| IHC, variation relative      | −44,7 %                   | −23,8 %                   | −57,3 %                   |
| IF, canal                    | Bleu                      | Rouge                     | Rouge                     |
| IF, positif → traité         | 25,99 → 25,99             | 64,05 → 28,81             | 64,05 → 28,81             |
| Viabilité, avant → après (%) | 91,23 → 50,91             | 92,48 → 64,29             | 92,48 → 64,29             |

**IHC :** l’hématoxyline est un contre-colorant des noyaux ; la mesure de Westhaven ne représente donc pas EpCAM. Son contrôle négatif (35,61 %) dépasse d’ailleurs son positif (15,48 %). Son rapport annonce 15,82 % pour les traités, contre 11,80 % après nettoyage (n = 2). Notre tendance rejoint celle de Northbridge, avec des valeurs différentes, avec des seuils différents (0–120 pour nous, 0–150 pour Northbridge), ce qui peut expliquer l’écart.

**IF :** le canal bleu de Northbridge donne la même valeur dans les trois conditions et ne permet pas d’évaluer EpCAM. Nos valeurs concordent avec celles de Westhaven.

**Viabilité :** nos comptages sont identiques à ceux de Westhaven, obtenus sans taille minimale. Northbridge applique un minimum de 200 px². Ce choix modifie fortement le résultat.

## Verdict scientifique

Sur ces données simulées, l’IHC (DAB) et l’IF (canal rouge) soutiennent une diminution du marquage EpCAM après traitement. La conclusion de Westhaven sur l’IHC n’est pas recevable (mauvais signal), de même que la mesure IF de Northbridge (mauvais canal). La viabilité apparente diminue dans toutes les analyses, mais son ampleur dépend des paramètres (−28,2 à −40,3 points).

## Fichiers et graphiques

- [Mesures Fiji](fiji_results.csv)
- [Comparaison complète](results/comparison_all.csv)
- [Synthèse IHC](results/ihc_summary.csv) et [synthèse viabilité](results/viability_summary.csv)
- [Graphiques](results/figures/)

## Limites

Une seule image par condition en IF et en viabilité.

Les données sont simulées. Les images IHC et IF traitées sont des dérivés numériques de champs positifs, pas des acquisitions biologiques indépendantes.

Des débris ou des cellules accolées peuvent fausser le comptage.

Aucun test statistique n’a été réalisé.

L’usage de Watershed et les versions de Python et des bibliothèques ne sont pas documentés.

## Reproduire l’analyse

Ouvrir les images dans Fiji et appliquer les paramètres décrits ci-dessus.

Exporter les mesures au format CSV.

Ouvrir analysis_starter.ipynb dans Google Colab, avec les fichiers CSV sources, et exécuter les cellules dans l’ordre :

- nettoyage (34 → 30 lignes, source intacte) ;
- ajout des 16 mesures Fiji du groupe (« Independent ») ;
- moyennes IHC, réduction entre positif et traité, graphique ;
- tableau des intensités rouges moyennes ;
- viabilité = vivants / (vivants + morts) × 100, graphique.

## Assistance IA

Claude (Anthropic) : aide à la structure et à la rédaction du README.

L’utilisation de l’intelligence artificielle a également servi à améliorer la clarté de la rédaction et à organiser la présentation des résultats. Les mesures expérimentales et les décisions finales concernant l’interprétation scientifique ont été vérifiées par les membres du groupe.

## Licence

Aucune licence n’a été attribuée à ce dépôt.
