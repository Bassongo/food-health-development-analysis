# Alimentation, santé et développement dans le monde en 2022

Projet d'analyse et visualisation de données, Master 1 Statistique pour l'évaluation et la
prévision, Université de Reims Champagne-Ardenne.

Enseignant : M. Philippe REGNAULT.
Groupe : ABALO Humberta Ornella, MARE Marc, SOUMARE Aissata.

## Question traitée

Dans quelle mesure la composition de l'alimentation disponible dans les pays est-elle associée
à leur niveau de développement socio-économique et à l'état de santé de leur population en 2022 ?

La démarche est descriptive. Les données sont transversales et agrégées au niveau du pays :
elles décrivent des associations, elles n'établissent aucune relation de cause à effet.

## Résultats en bref

- Le lien entre les deux familles de mesures est fort : coefficient RV de 0,70.
- Une seule dimension, le degré de développement, résume 43,8 % de ce qui distingue les
  143 pays sur 37 variables.
- Une seconde dimension, indépendante de la richesse, sépare des styles alimentaires : riz,
  légumes et poisson d'un côté, alcool, mil, sorgho et graisses animales de l'autre.
- La classification retient trois groupes de 37, 63 et 43 pays, fortement liés au revenu
  (V de Cramér de 0,75) sans s'y réduire.

## Données

| | |
|---|---|
| Individus | 143 pays, année 2022 |
| Variables | 41 colonnes : 2 identifiants, 2 qualitatives de contexte, 17 indicateurs de santé et de développement, 20 postes alimentaires |
| Sources | Banque mondiale, *World Development Indicators*, mise à jour du 13 juillet 2026. FAO, *Food Balances*, mise à jour du 28 octobre 2025 |
| Licence des sources | Creative Commons Attribution 4.0 |
| Appariement | code pays ISO 3166-1 alpha-3 |

Deux réserves, portées également dans les rapports. Les bilans de la FAO mesurent des
disponibilités au stade de la distribution, et non des consommations : les pertes et le
gaspillage au niveau des ménages ne sont pas déduits. Et deux indicateurs sur dix-sept ne sont
pas de 2022, faute de publication : la mortalité prématurée par maladie non transmissible est
de 2021, l'anémie des femmes de 2019.

Le libellé, l'unité, la source primaire et le code d'origine de chacune des 41 colonnes
figurent dans `donnees/dictionnaire_variables.md`.

## Contenu du dépôt

    donnees/
      base_pays_2022.csv            base de travail, 143 lignes et 41 colonnes
      dictionnaire_variables.md     libellé, unité et source des 41 colonnes
    rapports/
      rapport_final.qmd             rapport rendu, source
      rapport_technique.qmd         rapport technique, source commentée avec le code
      ressources/
        title.tex                   page de garde du rapport rendu
        logo-*.png                  logos détourés de la page de garde
        fond_page.png               fond de la page de garde
    livrables/
      rapport_final.pdf             rapport rendu, 17 pages
      rapport_technique.pdf         rapport technique, 36 pages
    archives/
      proposition_projet.pdf        proposition de projet déposée en septembre 2026
    _quarto.yml                     configuration de compilation
    .Rprofile                       réglage d'encodage appliqué aux sessions R du projet

Les sources sont dans `rapports/`, les PDF compilés dans `livrables/`. Les deux dossiers sont
versionnés : le correcteur peut lire les PDF sans rien recompiler.

Les deux rapports reposent sur les mêmes données et les mêmes calculs. Le rapport rendu expose
les résultats pour un lecteur non spécialiste, chaque terme technique y étant défini et repris
dans un glossaire. Le rapport technique montre le code, les tableaux de contributions, les
valeurs-tests et les contrôles de robustesse.

## Reproduire les résultats

Prérequis : R, Quarto, une distribution LaTeX complète, et la police Inter, libre et gratuite,
distribuée par Google Fonts. Sans Inter installée sur le système, la compilation du rapport
rendu échoue : c'est la seule dépendance qui n'est pas dans le dépôt.

Paquets R :

    install.packages(c("dplyr", "tidyr", "ggplot2", "FactoMineR", "factoextra",
                       "ggrepel", "knitr", "kableExtra", "maps", "corrplot"))

Paquets LaTeX, présents dans une installation TeX Live complète : `booktabs`, `longtable`,
`graphicx`, `tikz`, `pgfornament`, `fontspec`, `fancyhdr`, `scrbase`, `fvextra`, `needspace`.

Compilation, depuis la racine du dépôt :

    quarto render                               les deux rapports
    quarto render rapports/rapport_final.qmd    un seul rapport

Les PDF sont écrits dans `livrables/`. Les rendus HTML produits au passage ne sont pas
versionnés : ils pèsent huit mégaoctets et se régénèrent à l'identique.

Trois points sont réglés par le dépôt lui-même, il n'y a donc rien à modifier à la main.
`_quarto.yml` exécute le code R depuis la racine du projet, ce qui rend valable partout le
chemin `donnees/base_pays_2022.csv`. `.Rprofile` force une locale UTF-8, sans quoi les accents
des tableaux ressortent sous la forme `<U+00E9>` dans le PDF. Le même fichier fixe enfin la graine
aléatoire, la consolidation k-means de la classification et le placement des étiquettes des
graphiques tirant au hasard : deux compilations successives donnent ainsi exactement les mêmes
sorties.

Les versions exactes de R et des paquets ayant produit les PDF versionnés figurent en annexe du
rapport technique, dans la sortie de `sessionInfo()`.

## Méthodes employées

Analyse exploratoire univariée et bivariée, analyse en composantes principales normée sur les
37 variables quantitatives, analyse factorielle multiple à deux groupes pour équilibrer le bloc
santé et le bloc alimentation et mesurer leur liaison, classification ascendante hiérarchique
avec consolidation, et analyse factorielle des correspondances sur le croisement de la typologie
et des régions du monde.

Trois contrôles de robustesse accompagnent les résultats : kilocalories contre parts de la
ration, transformation logarithmique des variables très dissymétriques, et retrait des sept pays
les plus éloignés de l'origine. Le détail figure au chapitre 8 du rapport technique.

## Limites

Les 143 pays retenus sont ceux disposant des 37 indicateurs : la sélection écarte surtout des
pays à faible revenu, qui ne sont plus que 14 contre 50 pays à revenu élevé. Les valeurs sont
des moyennes nationales, et aucune conclusion individuelle ne peut en être tirée. Enfin, les
pays voisins se ressemblent par leur climat, leurs cultures agricoles et leur histoire : leurs
situations ne sont pas des observations indépendantes, ce dont aucune des méthodes employées
ne tient compte.

## Organisation du travail

Le travail a été réparti entre les trois membres du groupe, chacun sur sa propre branche, les
apports étant intégrés à `main` par demandes de fusion. Le détail des contributions est visible
dans l'historique et dans les statistiques de contribution du dépôt.
