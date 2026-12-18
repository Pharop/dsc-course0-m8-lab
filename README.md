# Aviation Accident Analysis
## Objectif

Ce projet analyse la gravité des accidents d’avion enregistrés à partir de 1983. Il compare les constructeurs et les modèles selon deux indicateurs : la fraction de personnes gravement ou mortellement blessées et la proportion d’avions détruits.

## Données analysées

Après nettoyage, le jeu de données contient 17 879 événements. Pour les comparaisons par taille, 14 519 événements ont été retenus : 13 743 avec 1 à 20 occupants et 776 avec plus de 20 occupants. Les 3 360 autres événements ont été exclus de ces comparaisons parce que le nombre d’occupants était manquant, illisible ou égal à zéro.

## Recommandations par constructeur

Les constructeurs ci-dessous sont à examiner en priorité selon leur classement combiné sur les blessures graves ou mortelles et la destruction.

| Groupe | Constructeur | Fraction moyenne de blessures graves ou mortelles | Taux de destruction |
|---|---|---:|---:|
| Petits avions | Grumman ACFT ENG COR–Schweizer | 20,7 % (58 événements) | 1,7 % (58 événements) |
| Petits avions | Aviat Aircraft Inc | 16,4 % (76 événements) | 4,0 % (75 événements) |
| Grands avions | Bombardier Inc | 2,9 % (43 événements) | 3,8 % (26 événements) |
| Grands avions | McDonnell Douglas | 1,2 % (33 événements) | 14,3 % (21 événements) |

Parmi les grands avions, Bombardier présente un taux de destruction inférieur à celui de McDonnell Douglas, tandis que McDonnell Douglas présente une fraction moyenne de blessures graves ou mortelles plus faible. Ces résultats décrivent la gravité des accidents enregistrés. Pour estimer le risque par vol, il faudrait aussi connaître le nombre de vols ou d’heures de vol.

## Recommandations par modèle

| Groupe | Modèle à examiner en priorité | Fraction moyenne de blessures graves ou mortelles | Événements renseignés |
|---|---|---:|---:|
| Petits avions | Diamond Aircraft DA 20 C1 | 0,0 % | 11 |
| Grands avions | Boeing 777 | 0,1 % | 31 |

Ces deux modèles présentent les fractions moyennes les plus faibles parmi les modèles comparés dans leurs groupes respectifs. La recommandation repose sur l’indicateur de blessures graves ou mortelles. Les effectifs, en particulier les 11 événements du Diamond DA 20 C1, invitent à la prudence avant de généraliser ces résultats.

## Facteurs associés à la gravité des accidents

### Conditions météorologiques
![Conditions météorologiques — petits avions](images/meteo_petits.png)
![Conditions météorologiques — grands avions](images/meteo_grands.png)

Dans les accidents enregistrés, les deux indicateurs de gravité sont plus élevés en conditions météorologiques de vol aux instruments (IMC) qu’en conditions météorologiques de vol à vue (VMC).

| Groupe | Fraction moyenne de blessures graves ou mortelles | Taux de destruction |
|---|---|---|
| Petits avions | 69,7 % en IMC (n = 711) et 26,9 % en VMC (n = 11 588) | 35,7 % en IMC (n = 705) et 7,3 % en VMC (n = 11 463) |
| Grands avions | 3,7 % en IMC (n = 57) et 2,3 % en VMC (n = 290) | 4,2 % en IMC (n = 24) et 2,0 % en VMC (n = 148) |

L’écart entre IMC et VMC est plus marqué chez les petits avions pour les deux indicateurs. Chez les grands avions, le taux de destruction en IMC repose sur 24 événements renseignés. La comparaison décrit une association observée dans les accidents enregistrés.

### Type de moteur
![Type de moteur — petits avions](images/moteur_petits.png)
![Type de moteur — grands avions](images/moteur_grands.png)

| Groupe | Indicateur | Valeur la plus faible | Valeur la plus élevée |
|---|---|---|---|
| Petits avions | Fraction moyenne de blessures graves ou mortelles | Turbofan (turboréacteur à double flux), 20,3 % (n = 177) | Turbojet (turboréacteur à simple flux), 48,3 % (n = 26) |
| Petits avions | Taux de destruction | Moteur à pistons, 8,2 % (n = 10 557) | Turbojet, 47,8 % (n = 23) |
| Grands avions | Fraction moyenne de blessures graves ou mortelles | Turbojet, 0,9 % (n = 29) | Turbopropulseur, 10,4 % (n = 20) |
| Grands avions | Taux de destruction | Turbojet, 0,0 % (n = 14) | Turbopropulseur, 13,3 % (n = 15) |

Parmi les catégories comparées, le turbojet présente les valeurs les plus élevées pour les petits avions et les plus faibles pour les grands avions. Les effectifs varient fortement selon le groupe et l’indicateur. Chez les grands avions à turbojet, le taux de 0,0 % correspond à zéro destruction sur 14 événements renseignés. Ces résultats décrivent des associations dans les accidents enregistrés.

## Notebooks

- [Nettoyage des données](Aviation_Accidents_Cleaning.ipynb)
- [Analyse et visualisations](Aviation_Accidents_Data_Analysis.ipynb)
