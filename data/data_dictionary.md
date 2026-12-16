# Dictionnaire des variables : `base_pays_2022.csv`

Projet ADD, M1 SEP, URCA Reims.
Base de travail : 143 pays, 41 variables, aucune valeur manquante.

> **Statut.** Ce dictionnaire n'existait pas : il correspond au ticket n° 6 du projet, qui n'a jamais été produit. Il a donc été reconstitué par rétro-ingénierie, en confrontant les valeurs de la base aux séries sources (API Banque mondiale, bilans alimentaires FAO). Chaque code indicateur indiqué ci-dessous a été vérifié par correspondance numérique exacte sur au moins trois pays témoins (Burkina Faso, France, États-Unis). Les deux écarts de millésime détectés sont signalés explicitement.

---

## 1. Identifiants et variables qualitatives

| Colonne | Libellé | Type | Modalités / format | Source |
|---|---|---|---|---|
| `iso3` | Code pays ISO 3166-1 alpha-3 | Texte | 3 lettres majuscules, clé primaire (143 valeurs uniques) | Norme ISO |
| `pays` | Nom usuel du pays en anglais | Texte | 143 valeurs uniques | Banque mondiale |
| `region` | Région géographique | Qualitatif nominal | 7 modalités | Banque mondiale, classification pays |
| `revenu` | Groupe de revenu | Qualitatif ordinal | 4 modalités | Banque mondiale, classification pays |

**Modalités de `region`** (7) : East Asia & Pacific, Europe & Central Asia, Latin America & Caribbean, Middle East North Africa Afghanistan & Pakistan, North America, South Asia, Sub-Saharan Africa.

**Modalités de `revenu`** (4, ordre croissant) : Low income, Lower middle income, Upper middle income, High income.

> **Point de vigilance.** Deux modalités de `region` comportent une espace finale parasite dans le fichier ("Latin America & Caribbean ", "Sub-Saharan Africa "), et une troisième contient des virgules. En R, appliquer `trimws()` avant `factor()`, sans quoi deux modalités distinctes peuvent apparaître. Pour `revenu`, imposer l'ordre à la main : `factor(revenu, levels = c("Low income", "Lower middle income", "Upper middle income", "High income"), ordered = TRUE)`.

---

## 2. Bloc santé et développement : 17 indicateurs

Source : Banque mondiale, World Development Indicators (WDI). Millésime 2022 sauf mention contraire.

| Colonne | Libellé français | Unité | Code WDI | Étendue observée |
|---|---|---|---|---|
| `esp_vie` | Espérance de vie à la naissance | Années | `SP.DYN.LE00.IN` | 54,1 à 83,6 |
| `mort_inf` | Mortalité infantile (moins de 1 an) | Pour 1 000 naissances vivantes | `SP.DYN.IMRT.IN` | 1,7 à 70,2 |
| `mort_mat` | Mortalité maternelle | Pour 100 000 naissances vivantes | `SH.STA.MMRT` | 1 à 1 016 |
| `fecondite` | Indice synthétique de fécondité | Naissances par femme | `SP.DYN.TFRT.IN` | 0,78 à 6,14 |
| `pib_hab_ppa` | PIB par habitant en parité de pouvoir d'achat | Dollars internationaux constants 2021 | `NY.GDP.PCAP.PP.KD` | 1 477 à 132 600 |
| `dep_sante_hab` | Dépense courante de santé par habitant | Dollars US courants | `SH.XPD.CHEX.PC.CD` | 15,9 à 12 586 |
| `eau_base` | Accès à un service d'eau potable de base | % de la population | `SH.H2O.BASW.ZS` | 35,1 à 100 |
| `assain_base` | Accès à un service d'assainissement de base | % de la population | `SH.STA.BASS.ZS` | 9,7 à 100 |
| `electricite` | Accès à l'électricité | % de la population | `EG.ELC.ACCS.ZS` | 14,0 à 100 |
| `pop65` | Population âgée de 65 ans et plus | % de la population totale | `SP.POP.65UP.TO.ZS` | 1,4 à 23,9 |
| `anemie_femmes` | Prévalence de l'anémie chez les femmes en âge de procréer (15 à 49 ans) | % des femmes concernées | `SH.ANM.ALLW.ZS` | 8,6 à 59,4 |
| `mort_mnt` | Mortalité prématurée par maladie non transmissible (cardiovasculaire, cancer, diabète, respiratoire chronique) entre 30 et 70 ans | % | `SH.DYN.NCOM.ZS` | 6,9 à 40,6 |
| `emploi_agri` | Emploi dans l'agriculture | % de l'emploi total | `SL.AGR.EMPL.ZS` | 0,76 à 73,9 |
| `internet` | Individus utilisant Internet | % de la population | `IT.NET.USER.ZS` | 9,6 à 100 |
| `urbain` | Population urbaine | % de la population totale | `SP.URB.TOTL.IN.ZS` | 14,7 à 100 |
| `depenses_poche` | Dépenses de santé restant à la charge des ménages | % de la dépense courante de santé | `SH.XPD.OOPC.CH.ZS` | 3,7 à 79,1 |
| `tuberculose` | Incidence de la tuberculose | Pour 100 000 habitants | `SH.TBS.INCD` | 0,77 à 632 |

### Deux écarts de millésime à déclarer dans le rapport

La base s'intitule « 2022 », mais deux séries ont en réalité été prélevées sur une année antérieure, la série WDI ne couvrant pas 2022 :

- `mort_mnt` : valeurs de **2021**. La série `SH.DYN.NCOM.ZS` s'arrête avant 2022. Vérification : Burkina Faso 23,4, France 10,2, États-Unis 13,7, qui sont exactement les valeurs 2021.
- `anemie_femmes` : valeurs de **2019**. Vérification : Burkina Faso 43,9, France 10,4, États-Unis 12,5, qui sont exactement les valeurs 2019 ; les valeurs 2022 de la même série seraient 43,7, 12,4 et 14,2.

Ces deux variables restent utilisables, mais la note de bas de tableau du rapport doit le mentionner, sans quoi la base est présentée comme une coupe transversale homogène alors qu'elle ne l'est pas tout à fait.

---

## 3. Bloc alimentation : 20 postes de la ration énergétique

Source : FAO, bilans alimentaires (Food Balance Sheets), élément « disponibilité alimentaire en énergie », année 2022.

**Unité commune : kilocalories par habitant et par jour (kcal/hab/j).**

Unité confirmée par reconstitution : la somme des 20 postes redonne la disponibilité énergétique totale connue de chaque pays (Burkina Faso 2 723, Inde 2 553, France 3 516, États-Unis 3 926 kcal/hab/j).

| Colonne | Libellé français | Étendue observée |
|---|---|---|
| `ble` | Blé et produits dérivés | 17,6 à 1 635 |
| `mais` | Maïs et produits dérivés | 0 à 1 153 |
| `riz` | Riz et produits dérivés | 7,3 à 1 652 |
| `mil_sorgho_autres` | Mil, sorgho et autres céréales | 0,41 à 1 184 |
| `racines_tuberc` | Racines et tubercules | 17,2 à 1 353 |
| `sucres` | Sucres et édulcorants | 20,5 à 593,7 |
| `legumineuses` | Légumineuses à graines | 1 à 374,2 |
| `fruits_coque` | Fruits à coque | 0 à 120,8 |
| `oleagineux` | Graines oléagineuses | 2,5 à 262,4 |
| `huiles_veg` | Huiles végétales | 71,6 à 765,2 |
| `legumes` | Légumes | 4,9 à 306,9 |
| `fruits` | Fruits hors fruits à coque | 5,7 à 609 |
| `stimulants` | Stimulants (café, thé, cacao) | 0,26 à 151,1 |
| `alcool` | Boissons alcoolisées | 0 à 333,5 |
| `viande` | Viandes | 16,9 à 702,3 |
| `abats` | Abats | 0,57 à 111,1 |
| `graisses_anim` | Graisses animales | 0,94 à 580,1 |
| `lait` | Lait et produits laitiers hors beurre | 4,2 à 698,3 |
| `oeufs` | Œufs | 0,23 à 89,1 |
| `poissons_fdm` | Poissons et fruits de mer | 0,84 à 164,2 |

> **Point de vigilance sur `mil_sorgho_autres`.** Cette colonne porte la signature numérique d'un poste résiduel calculé par soustraction (valeurs du type 19,649999999999977 pour la France, 59,95999999999992 pour les États-Unis, alors que tous les autres postes sont arrondis à deux décimales). Elle agrège donc vraisemblablement le reste des céréales après retrait du blé, du maïs et du riz. À traiter comme une variable d'appoint, et non comme un poste FAO élémentaire.

---

## 4. Conséquences pour l'analyse

1. **Variables actives de l'ACP** : les 37 variables quantitatives sont d'unités hétérogènes (années, dollars, pourcentages, kcal). L'**ACP normée** est donc obligatoire, et il faut le justifier dans le rapport.
2. **Redondance de bloc** : à l'intérieur du bloc alimentaire, les 20 postes sont liés par une contrainte de somme proche d'une constante par pays (la ration totale). Cela crée une structure de données compositionnelles et une quasi-dépendance linéaire dont il faut s'attendre à voir la trace sur les premiers axes.
3. **Variables supplémentaires** : `region` et `revenu` sont les candidates naturelles en qualitatives supplémentaires (`quali.sup`), `pays` et `iso3` servant uniquement d'étiquettes d'individus.
4. **Fortes asymétries** : `mort_mat` (1 à 1 016), `tuberculose` (0,77 à 632), `pib_hab_ppa` (1 477 à 132 600) sont très dissymétriques. Examiner les distributions avant de conclure sur les contributions, car quelques pays extrêmes peuvent capter à eux seuls un axe.

---

## 5. Reproductibilité

Les codes WDI ci-dessus permettent de régénérer intégralement le bloc santé :

```r
library(WDI)
codes <- c(esp_vie = "SP.DYN.LE00.IN", mort_inf = "SP.DYN.IMRT.IN",
           mort_mat = "SH.STA.MMRT", fecondite = "SP.DYN.TFRT.IN",
           pib_hab_ppa = "NY.GDP.PCAP.PP.KD", dep_sante_hab = "SH.XPD.CHEX.PC.CD",
           eau_base = "SH.H2O.BASW.ZS", assain_base = "SH.STA.BASS.ZS",
           electricite = "EG.ELC.ACCS.ZS", pop65 = "SP.POP.65UP.TO.ZS",
           anemie_femmes = "SH.ANM.ALLW.ZS", mort_mnt = "SH.DYN.NCOM.ZS",
           emploi_agri = "SL.AGR.EMPL.ZS", internet = "IT.NET.USER.ZS",
           urbain = "SP.URB.TOTL.IN.ZS", depenses_poche = "SH.XPD.OOPC.CH.ZS",
           tuberculose = "SH.TBS.INCD")

# Attention : anemie_femmes a ete prelevee en 2019 et mort_mnt en 2021,
# les 15 autres en 2022.
wdi <- WDI(country = "all", indicator = codes, start = 2019, end = 2022)
```

Le bloc alimentaire se récupère sur FAOSTAT, domaine « Food Balances (2010-) », élément « Food supply (kcal/capita/day) », année 2022, puis agrégation des articles en 20 groupes.

---

*Dictionnaire reconstitué le 23 novembre 2026 par vérification numérique contre les sources primaires.*
