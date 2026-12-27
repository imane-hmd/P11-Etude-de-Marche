# Projet 11 – Étude de marché à l'international

## La Poule qui chante – Identification des marchés prioritaires à l'exportation

**Formation Data Analyst | OpenClassrooms | Octobre 2026**

---

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données et périmètre](#2-données-et-périmètre)
3. [Démarche et méthodologie](#3-démarche-et-méthodologie)
4. [Outils et technologies](#4-outils-et-technologies)
5. [Résultats de l'analyse](#5-résultats-de-lanalyse)
6. [Impact métier et recommandations](#6-impact-métier-et-recommandations)
7. [Limites et perspectives](#7-limites-et-perspectives)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

Dans le cadre d'une mise en situation professionnelle, La Poule qui chante, entreprise française spécialisée dans l'élevage et la commercialisation de poulets biologiques, souhaite développer son activité à l'international.

L'objectif de cette mission est d'identifier les marchés présentant le meilleur potentiel d'exportation et de formuler des recommandations stratégiques à destination du comité exécutif (COMEX).

Les principaux besoins métiers sont :

- Identifier les marchés internationaux les plus attractifs.
- Évaluer leur potentiel économique et commercial.
- Prendre en compte les risques liés à l'environnement des affaires.
- Prioriser les pays à étudier avant tout engagement commercial ou financier.

## 2. Données et périmètre

L'étude repose sur des données de 2017 issues de trois sources complémentaires.

| Source | Données exploitées |
|---|---|
| FAO | Population, consommation, production, importations, exportations et disponibilité de volaille |
| Banque mondiale | PIB par habitant, urbanisation et stabilité politique |
| Heritage Foundation | Indice de liberté commerciale |

La sélection des variables s'appuie sur une analyse PESTEL adaptée aux enjeux de l'entreprise.

### Qualité et périmètre des données

- 172 pays dans le périmètre initial.
- 142 pays retenus après nettoyage.
- 11 variables d'analyse.
- Plus de 85 % de la population mondiale couverte.
- Aucun doublon ni valeur manquante dans le jeu de données final.

Les valeurs atypiques correspondant à des réalités économiques et démographiques ont été conservées.

## 3. Démarche et méthodologie

La démarche analytique s'articule autour des étapes suivantes :

1. Cadrage des besoins métiers et sélection des indicateurs à partir de l'analyse PESTEL.
2. Collecte, nettoyage et harmonisation des données issues de plusieurs sources.
3. Consolidation des données et contrôles de qualité et de cohérence.
4. Analyse exploratoire des distributions, des valeurs atypiques et des corrélations.
5. Standardisation des variables et analyse en composantes principales (ACP).
6. Segmentation des pays par classification ascendante hiérarchique (CAH), puis par K-Means.
7. Comparaison des groupes et construction d'un score d'attractivité.
8. Priorisation des marchés et formulation de recommandations stratégiques au COMEX.

## 4. Outils et technologies

| Outils et méthodes | Utilisation |
|---|---|
| Python | Préparation, traitement et analyse des données |
| Jupyter Notebook | Développement et documentation des analyses |
| Pandas | Nettoyage, transformation et jointure des données |
| Matplotlib et Seaborn | Visualisations statistiques |
| Scikit-learn | Standardisation, ACP, K-Means et normalisation |
| Classification ascendante hiérarchique | Segmentation des pays selon la méthode de Ward |
| PESTEL | Sélection des indicateurs selon les enjeux métiers |
| PowerPoint | Restitution des résultats au COMEX |

## 5. Résultats de l'analyse

### Analyse multidimensionnelle

L'analyse en composantes principales a permis de synthétiser les 11 variables et d'identifier deux dimensions principales :

| Axe factoriel | Variance expliquée | Interprétation |
|---|---|---|
| F1 | 37,70 % | Niveau de vie et consommation de volaille |
| F2 | 25,34 % | Taille du marché et volumes de la filière avicole |
| Total F1-F2 | 63,04 % | Information restituée sur le premier plan factoriel |

### Segmentation des marchés

La comparaison de la CAH et du K-Means a conduit à retenir une segmentation en quatre groupes.

| Groupe K-Means | Profil | Orientation stratégique |
|---|---|---|
| Cluster 1 | Marchés à faible revenu et risque élevé | Non prioritaires |
| Cluster 2 | Grandes puissances agroalimentaires | Hors cible prioritaire |
| Cluster 3 | Marchés solvables et attractifs | Cible prioritaire |
| Cluster 4 | Économies intermédiaires | Cibles secondaires |

### Identification du groupe cible

Le cluster 3, composé de 25 pays, présente la combinaison la plus favorable selon les critères retenus.

| Indicateur | Résultat moyen |
|---|---|
| PIB par habitant | 49 132 USD |
| Importations de volaille | 293 milliers de tonnes |
| Consommation annuelle par habitant | 29,2 kg |
| Indice de stabilité politique | +0,66 |
| Score d'attractivité | 0,56 |

## 6. Impact métier et recommandations

Cette étude constitue un outil d'aide à la décision permettant à la direction de concentrer ses ressources sur les marchés les plus prometteurs.

### Recommandations stratégiques

**Priorité 1 – Marchés européens**

- Allemagne : marché recommandé pour un projet pilote.
- Pays-Bas : potentiel commercial et logistique.
- Luxembourg, Danemark et Irlande : perspectives complémentaires de développement.

**Priorité 2 – Grand export**

- Japon et Royaume-Uni : opportunités commerciales à approfondir.
- Pays du Golfe : potentiel de consommation et d'importation, sous réserve des exigences réglementaires et des certifications nécessaires.

### Bénéfices métiers attendus

- Réduction du périmètre des études de marché approfondies.
- Meilleure allocation des ressources commerciales.
- Priorisation des investissements et des actions de prospection.
- Anticipation des contraintes logistiques, sanitaires et réglementaires.
- Appui à la construction d'une stratégie de développement international progressive.

## 7. Limites et perspectives

### Limites de l'étude

- Données portant sur l'année 2017, nécessitant une actualisation avant toute décision opérationnelle.
- Exclusion des pays présentant des données manquantes.
- Analyse principalement macroéconomique et sectorielle.
- Résultats dépendants des variables, des méthodes de segmentation et des critères de scoring retenus.
- Absence d'analyse détaillée du marché spécifique de la volaille biologique.
- Absence de validation commerciale sur le terrain.

### Perspectives d'amélioration

- Actualiser les données économiques et commerciales.
- Approfondir les habitudes de consommation et la demande de produits biologiques.
- Étudier la concurrence locale et les prix de marché.
- Évaluer les coûts logistiques et la rentabilité prévisionnelle.
- Vérifier les exigences sanitaires, douanières et réglementaires.
- Identifier des partenaires commerciaux et des distributeurs potentiels.

Les résultats constituent un pré-ciblage stratégique et non une validation définitive de la faisabilité commerciale.

## 8. Compétences mobilisées

| Domaine | Compétences mobilisées |
|---|---|
| Analyse métier | Comprendre les besoins de la direction et sélectionner les indicateurs pertinents |
| Collecte et préparation | Collecter, nettoyer et consolider des données multi-sources |
| Analyse statistique | Réaliser des analyses multivariées pour comprendre les corrélations |
| Réduction dimensionnelle | Réduire la dimension d'un jeu de données par ACP |
| Sélection des variables | Identifier les variables pertinentes pour la modélisation |
| Machine learning | Exploiter des modèles d'apprentissage non supervisé |
| Visualisation | Interpréter et restituer les résultats statistiques |
| Aide à la décision | Construire un score d'attractivité et prioriser les marchés |
| Communication | Présenter des recommandations stratégiques à un public non technique |

[Consulter le référentiel des compétences et preuves associées](https://github.com/imane-hmd/imane-hmd/blob/main/README.md#compétences-et-preuves-associées)

## 9. Livrables et preuves associées

### Livrables principaux

| Livrable | Description | Accès |
|---|---|---|
| Notebook 1 | Collecte, préparation, nettoyage et analyse exploratoire des données | [Consulter le notebook](./Livrables/Hamidouche_Imane_1_preparation_nettoyage_analyse_exploratoire_092026.ipynb) |
| Notebook 2 | ACP, clustering, visualisations et recommandations stratégiques | [Consulter le notebook](./Livrables/Hamidouche_Imane_2_clustering_visualisations_092026%2021.23.13.ipynb) |
| Présentation | Synthèse de l'étude et recommandations destinées au COMEX | [Consulter le PDF](./Livrables/Hamidouche_Imane_3_presentation_102026.pptx.pdf) |

---

**[Retour au portfolio professionnel](https://github.com/imane-hmd)**
