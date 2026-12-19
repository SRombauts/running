---
date: 2026-12-19
type: race
status: completed
event: "Viens battre ton record"
distance_km: 5
distance_source: official_ffa_course
duration_seconds: 1359
time_source: official_mydatarun
gps_distance_km: 5.00901
gps_timer_duration_seconds: 1358.227
gps_elapsed_duration_seconds: 1359.694
gps_source: Garmin_FIT
heart_rate_average_bpm: 177
heart_rate_max_bpm: 200
heart_rate_source: Garmin_HRM_200
heart_rate_sensor_identification: confirmed_in_fit_device_info
elevation_gain_m: 16
elevation_source: Garmin_FIT
---

# Viens battre ton record — 5 km, Paris, 19 décembre 2026

## Résultat officiel

- **22'39" (nouveau record personnel sur 5 km)**, confirmé le jour même par la notification MyDataRun « RP validé » transmise par le coureur.
- Allure moyenne sur 5 km : 4'31,8"/km (13,25 km/h).
- Parcours officiel FFA des Championnats de France sur l'anneau Raymond-Poulidor (bois de Vincennes) ; performances homologuées selon le [règlement de l'événement](https://www.athle.fr/reglement/INFOS_5km2026-1.pdf). Classement et mesurage détaillé non fournis.
- Gain de 3'21" (12,9 % du temps) par rapport à la Foulée Suresnoise du 3 octobre (26'00"). La Novemb’Run (22'47" sur 4,70 km estimés, équivalent Riegel 5 km 24'20") reste une référence distincte et non un 5 km validé.

## Contexte et objectif

- Inscription confirmée le 15 novembre ; épreuve gratuite chronométrée par puce, sur le parcours [annoncé par la FFA](https://www.athle.fr/contenu/championnats-de-france-du-5-km-2027-paris/7183).
- [Plan Campus Coach 5 km](../../../plans/2026-12-01-campus-coach-5km-rp.md) ; objectif initial sub-24, stratégie discutée à 23'40", allure spécifique corrigée le 5 décembre à 4'41"/km (23'25", cible antérieure 4'33"/km). Prévision pré-course Garmin déclarée : 22'30" ; Strava et Campus Coach : 23'25".
- Objectif secondaire avant la course : observer la FC en fin d'effort et comparer le maximum au test du 16 octobre (198 bpm), sans chercher à forcer une valeur cardiaque au détriment de la performance ou de la sécurité.
- Après les séances exigeantes des 11 et 14 décembre, priorité donnée à la récupération.
- Le coureur a choisi de suivre la meneuse de 23 min plutôt que celle de 24 min, a volontairement laissé un peu d'écart durant les deux premiers kilomètres (effort déjà difficile au deuxième), est revenu sur elle, l'a dépassée dans le dernier kilomètre et a sprinté à l'arrivée.

## Mesures Garmin FIT (distinctes du résultat officiel)

| Indicateur | Valeur |
|---|---:|
| Distance GPS | 5,00901 km |
| Temps chronométré | 22'38,227" |
| Temps écoulé | 22'39,694" |
| Allure moyenne GPS (temps chronométré) | 4'31,2"/km |
| FC moyenne / maximale affichée | 177 / 200 bpm |
| D+ / D− | 16 / 20 m |
| Cadence moyenne / maximale | 166 / 180 pas/min |
| Vitesse de pointe enregistrée | 20,6 km/h (2'55"/km, ponctuelle) |

Démarrage de l'enregistrement environ 10 s après le départ et arrêt également tardif (déclaration du coureur). Le temps officiel et le temps chronométré Garmin sont par coïncidence très proches, mais les bornes diffèrent. Aucune correction artificielle des données FIT ; l'estimation avant publication du chrono officiel (22'35"–22'40") était cohérente.

### Tours GPS

| Km | Durée | FC moy./max. (bpm) |
|---|---:|---:|
| 1 | 4'35,7" | 160/168 |
| 2 | 4'39,5" | 166/169 |
| 3 | 4'38,6" | 181/186 |
| 4 | 4'26,4" | 185/189 |
| 5 | 4'09,4" | 192/200 |

Premier 2,5 km GPS : environ 11'38" ; second : 10'51" (negative split d'environ 47 s, interpolation des relevés GPS à 1 Hz jusqu'à 5 km, hors prolongation). Les tours ne représentent pas nécessairement les bornes kilométriques exactes du parcours.

### Fin de course et fréquence cardiaque

| Portion GPS | Allure moyenne approximative |
|---|---:|
| 4 000–4 500 m | 4'21"/km |
| 4 500–4 900 m | 4'03"/km |
| 4 900–5 000 m | 3'38"/km (ralentissement inclus) |

- Accélération soutenue bien avant le sprint (dernier kilomètre : 4'09"/km). Sur 100 m juste avant le ralentissement (4 890–4 990 m GPS), environ 20,4 s ; pointe instantanée à 20,6 km/h.
- Premier relevé à 198 bpm vers 4,696 km GPS, puis FC autour de 196–198 bpm jusqu'au sprint ; trois relevés à 200 bpm vers 4,967–4,982 km.
- **Capteur vérifié dans le FIT** : messages `device_info` au début et en fin d'enregistrement, fabricant Garmin (1), produit 4606 (HRM 200), type capteur cardiaque, connexion Bluetooth Low Energy (3). Identification via [profil officiel FIT SDK](https://github.com/garmin/fit-python-sdk/blob/main/garmin_fit_sdk/profile.py), port de la ceinture confirmé par le coureur. Cela ne prouve pas indépendamment l'origine de chaque relevé en cas de basculement éventuel vers le capteur optique.
- Nouveau maximum observé de 200 bpm, cohérent avec le plateau à 198 bpm mesuré au test du 16 octobre. FCmax de travail proposée : 200 bpm, sans preuve de la FCmax physiologique ni confirmation de modification des réglages des applications.

### Meilleures fenêtres glissantes (FIT)

| Durée | Distance GPS | Vitesse moyenne |
|---|---:|---:|
| 5 min | 1 188 m | 14,26 km/h |
| 6 min | 1 417 m | 14,17 km/h |
| 6'25" | 1 512 m | 14,14 km/h |
| 8 min | 1 872 m | 14,04 km/h |

Calculs sur les relevés à 1 Hz de l'activité jusqu'à 5 km GPS. La fenêtre de 6'25" dépasse légèrement le test de 1 500 m sur piste du 16 octobre, malgré la distance déjà parcourue ; différence à interpréter avec la précision GPS. Ce ne sont pas des tests maximaux isolés.

## Estimations de performance (à partir du chrono officiel)

- VDOT Daniels–Gilbert : environ 43,0 (Novemb’Run : 39,6 sur 4,70 km estimés). Indice de performance, non VO2max mesurée.
- Projection de la vitesse maximale moyenne sur six minutes : Riegel (exposant 1,06) environ 14,28 km/h (1 428 m), Daniels–Gilbert environ 14,63 km/h ; hypothèse d'une allure 5 km à 90–92 % de la VMA : 14,40–14,72 km/h.
- **VMA de travail proposée : 14,5 km/h**, ordre de grandeur 14,3–14,7 km/h, contre 14,3 retenus après le test du 16 octobre. Ces estimations ne sont pas une mesure de vVO2max, ne remplacent pas automatiquement les allures Campus Coach.

## Bilan et enseignements déclarés

- Stratégie jugée réussie par le coureur : poursuivre la marque de 23 minutes tout en adaptant son effort, terminer nettement plus vite et atteindre un pic de FC très élevé.
- Rester au contact de la meneuse aurait potentiellement lissé l'effort ; davantage de confiance et une meilleure répartition pourraient faire gagner 10–20 s selon la forme du jour (hypothèse du coureur, non démontrée). Un départ plus rapide aurait aussi pu compromettre la fin de course.
- Priorité désormais à la régularité et à la progression par l'entraînement plutôt qu'à une nouvelle tentative maximale de 5 km ; récupération et transition avant le cycle 10 km programmé dès le 3 janvier 2027.

## Provenance et limites

Notification officielle MyDataRun reçue le 19 décembre (capture du coureur), fichier FIT original Garmin (session, tours, 1 360 relevés et métadonnées du capteur) et déclaration du coureur. Ni le fichier brut ni la capture nominative ne sont publiés. Les valeurs GPS, la fréquence cardiaque et les prédictions sont distinctes du résultat officiel.
