# Estimer le carbone organique et la fertilité des sols avec des données satellitaires gratuites

English version: [`README.md`](README.md)

**Un cadre statistique d’aide à la décision pour les enquêtes pédologiques**

Touati Saber · Recherche doctorale en cours · Décembre 2026

Les analyses de sol en laboratoire coûtent cher. Mes recherches doctorales examinent dans quelle mesure les données satellitaires gratuites permettent de réduire le nombre d’échantillons nécessaires, au service des politiques agricoles et de la cartographie de la fertilité. Les modèles estiment le carbone organique (CO) de l’horizon 0–20 cm et classent les sols par niveau de fertilité, à partir de 47 442 sites mondiaux de l’Open Soil Spectral Library (OSSL).

Les données d’entrée sont le radar Sentinel-1, l’optique Sentinel-2, la topographie, le climat et la lithologie, sans coordonnées ni mesures de laboratoire. Un nouveau lieu doit être décrit selon les mêmes règles d’extraction que les sites d’apprentissage. Les erreurs et les intervalles sont exprimés en % CO.

## Résultat principal : ce que permettent 30 échantillons de terrain

Un modèle entraîné sans aucune donnée africaine a été appliqué à 925 sites d’Afrique subsaharienne, puis corrigé avec quelques analyses locales (médianes de 100 tirages, évalués dans d’autres blocs de 50 km). La couverture est la part des mesures comprises dans l’intervalle.

| Échantillons locaux | Blocs de 50 km | RMSE | Demi-largeur de l’intervalle à 90 % | Couverture (cible : 90 %) |
| --- | ---: | ---: | ---: | ---: |
| Aucun | — | 1,436 | ±7,62 | 94,0 % |
| 30 groupés | 3 | 1,303 | ±1,04 | 78,6 % |
| **30 dispersés** | **20** | **1,285** | **±1,46** | **90,9 %** |
| 50 dispersés | 26,5 | 1,272 | ±1,48 | 90,8 % |

Trente échantillons dispersés réduisent la demi-largeur de l’intervalle de 81 %, et l’erreur de calibration des probabilités de fertilité (ECE, 0 est parfait) passe de 0,280 à 0,087–0,101. Les mêmes trente échantillons, groupés dans 3 blocs, donnent une fausse assurance : l’intervalle est plus étroit, mais il manque trop de mesures. Mieux vaut donc multiplier les lieux que les échantillons au même endroit. L’étude ne modélise pas les coûts monétaires.

![Effet du nombre d’échantillons locaux, groupés ou dispersés](figures/fig_cell7_africa_localization_curve.png)

*Figure 1. Effet des échantillons locaux en Afrique subsaharienne (légendes en anglais). A : échantillons groupés. B : échantillons dispersés.*

## Méthode de validation

Avec un découpage aléatoire, 41,3 % des sites de test auraient un site d’apprentissage à moins de 1 km. Trois tests plus stricts le remplacent :

- **CV, validation croisée spatiale :** 3 437 blocs de 50 km, exclus en entier. Il ne reste que 0,55 % de sites de test aussi proches.
- **LODO, transfert régional :** quatre régions (Europe, États-Unis, Afrique, Canada), chacune prédite par des modèles qui ne l’ont jamais vue.
- **WOODWELL, contrôle entre laboratoires :** échantillons européens mesurés dans un second laboratoire.

## Performances

| Étape | Données | RMSE (CV) | R² (CV) | RMSE (LODO) |
| --- | --- | ---: | ---: | ---: |
| `M0` | Topographie et climat | 7,832 | 0,197 | 7,834 |
| `M1` | Sentinel-1 | 8,521 | 0,050 | 7,675 |
| `M2` | Sentinel-1 et topographie | 8,278 | 0,103 | 7,927 |
| `M3` | Sentinel-1, topographie et climat | 7,752 | 0,214 | 7,646 |
| **`M4`** | **`M3` et Sentinel-2** | **7,713** | **0,222** | **7,536** |

*Combinaison de modèles NNLS, tous les sols. LODO : moyenne de l’Europe, des États-Unis et de l’Afrique ; le Canada ne compte que 88 sites.*

- **Tous les sols.** Les sols à plus de 12 % CO forment 8,1 % des sites, mais 92 % de l’erreur quadratique de `M4`, le modèle de référence.
- **Sols minéraux (jusqu’à 12 % CO).** La RMSE passe de 2,217 avec `M4` à 1,705 avec des modèles dédiés, si l’on sait d’avance que le sol est minéral. Sans cette information, `2Peak-DZ-MineralSafe` atteint 1,737, mais il est moins précis que `M4` sur l’ensemble des sols (8,437).
- **Classes de fertilité.** `Track E1` distingue les sols pauvres (moins de 1 % CO), fertiles et organiques (plus de 12 %). Sa ROC-AUC (0,5 équivaut au hasard) est de 0,899 pour les sols organiques. Entre sols pauvres et fertiles en Afrique, elle est de 0,841 en CV et de 0,808 sans aucune donnée africaine d’apprentissage.

## Où une prédiction est fiable

**Domaine d’applicabilité (AOA).** Un indice signale les sites trop différents des sols d’apprentissage. En CV, la RMSE des sols minéraux passe de 1,698 dans le domaine à 2,923 en dehors. Quand leur région est exclue, seuls 2,2 % des sites africains et 4,3 % des sites américains sont jugés dans le domaine. L’alerte n’est pas infaillible : c’est le cas de 50,0 % des sites canadiens, alors que la prédiction y échoue.

![Domaine d’applicabilité : distance aux sols d’apprentissage et erreur](figures/fig_cell7_aoa_di_diagnostics.png)

*Figure 2. Distance aux sols d’apprentissage et erreur, dans le domaine (bleu) et en dehors (orange). L’« African block » est une maille de 16 sites dont `M4` surestime fortement la teneur en carbone.*

**Intervalles conformes (WCP90).** En CV, ils contiennent 89,7 % des mesures, avec une demi-largeur médiane de ±1,97 % CO pour les 35 552 sites nettement minéraux et situés dans le domaine. Sans échantillons locaux, la couverture est de 86,8 % pour le second laboratoire, 85,4 % pour l’Europe, 82,2 % pour les États-Unis et 15,9 % pour le Canada. Elle atteint 94,1 % en Afrique, mais avec des intervalles très larges.

![Qualité des intervalles : couverture, quantiles, histogrammes PIT et largeur](figures/fig_cell7_wcp_four_card.png)

*Figure 3. Qualité des intervalles : couverture, écarts des quantiles, histogrammes PIT (plats dans l’idéal), largeur et erreur.*

## Quel modèle pour quel besoin

| Besoin | Modèle | Condition d’emploi |
| --- | --- | --- |
| Référence pour tous les sols | `M4`, combinaison NNLS | Sous-estime fortement les tourbes |
| Sol pauvre, fertile ou organique | `Track E1` | Recalibrer les probabilités dans une nouvelle région |
| Teneur en carbone d’un sol agricole, avec intervalle et alerte | `2Peak-DZ-MineralSafe`, AOA et WCP90 | Expérimental ; à éviter pour les sols organiques |
| Région sans données d’apprentissage | Le même modèle, avec calibration locale | Disperser les échantillons sur toute la région |

## Limites

- **Positions imprécises :** 86 % des sites (Europe) sont localisés à environ 1 000 m seulement.
- **Tourbes :** seuls 14 % des sols organiques sont reconnus avec une probabilité d’au moins 0,5.
- **Algérie :** aucune donnée algérienne n’a encore été utilisée. Les sites africains, tous subsahariens, ne représentent pas ses sols calcaires et arides.
- **Tirage unique :** dans un quart des tirages à 30 échantillons dispersés, la couverture est inférieure à 85 %. Une campagne réelle doit garder des échantillons de contrôle.
- **Calibration locale :** elle corrige le niveau moyen, pas le classement des sites (R² de 0,11 en Afrique). Le modèle africain a été retenu après examen de ses résultats ; un test indépendant reste nécessaire.
- **Portée :** la fertilité se réduit ici au carbone organique, et l’extraction automatique des données pour un lieu quelconque reste à construire.

## Prochaines étapes

La suite de mes recherches doctorales élargira les couches d’observation de la Terre multicapteurs, notamment au radar de plus grande longueur d’onde et au contexte d’occupation du sol, et validera la calibration locale sur le terrain en Algérie.

## Portée, avertissement et droits d’auteur

Recherche doctorale personnelle, menée exclusivement sur des jeux de données publics et ouverts (OSSL v1.2, Copernicus Sentinel-1/2, grilles publiques de climat et de relief). Les opinions, les méthodes et les résultats n’engagent que l’auteur et ne représentent ni des positions institutionnelles officielles, ni des données administratives internes. Le code complet et la chaîne de reproductibilité sont conservés dans un dépôt de recherche privé pendant la durée du doctorat.

Contient des données Copernicus Sentinel modifiées (2017–2023). Données de sol : Open Soil Spectral Library.

© 2026 Touati Saber — Tous droits réservés. Présentation publique d’une recherche doctorale en cours ; les figures et le texte ne peuvent être réutilisés sans autorisation et sans mention de l’auteur.
