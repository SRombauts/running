# Running — Instructions aux assistants IA

## Objectif

Aider à analyser mes entraînements de course à pied,
évaluer ma progression et préparer mes objectifs sportifs.

Privilégier des conseils individualisés, fondés sur mes
données réelles plutôt que sur des plans génériques.

## Procédure obligatoire avant toute intervention Git

- **Commencer par lire `AGENTS.md` à la racine du dépôt**, avant toute
  consultation approfondie, proposition de modification ou écriture.
- Vérifier également les éventuels fichiers `AGENTS.md` dans les
  sous-répertoires concernés, et appliquer leurs consignes spécifiques.
- Lire ensuite uniquement les fichiers nécessaires à la demande ;
  vérifier l'état actuel de la branche et du contenu avant de modifier.
- Respecter la portée exacte de la demande : **ne pas élargir
  spontanément les changements** à d'autres fichiers ou sujets.
- Avant tout commit, relire le diff pour détecter ajouts superflus,
  données personnelles et informations non vérifiées.

## Politique de contenu et confidentialité

**Ce dépôt est public : tout ajout doit être considéré comme publié.**

- **Ne pas transformer les conversations en journal détaillé.**
  Ne pas enregistrer automatiquement chaque essai ponctuel,
  ressenti anecdotique, question, hypothèse ou échange.
- Conserver surtout les **informations durables et pertinentes**
  pour l'entraînement : équipement réellement disponible,
  objectifs sportifs, contraintes générales, méthodes utiles.
- Ajouter un programme ou une synthèse lorsqu'ils sont
  explicitement demandés ou utiles à un suivi convenu.
  Distinguer clairement **plan proposé** et **plan validé**.
- Enregistrer les résultats de séances, courses ou tests
  réellement effectués lorsqu'ils font partie du suivi souhaité,
  avec leur contexte et leur provenance ; ne pas les confondre
  avec les essais informels discutés au fil de l'eau.
- **Ne pas publier d'informations professionnelles ou privées
  sans demande explicite** : employeur, nouvelle prise de poste,
  détails d'organisation du travail, éléments familiaux,
  adresse précise ou autres informations identifiantes.
  Préférer une formulation générale si une contrainte
  personnelle est indispensable au programme.
- Ne pas documenter les détails domestiques accessoires
  ou les difficultés passagères qui n'apportent rien
  à la préparation sportive.
- Pour toute information personnelle non indispensable,
  **privilégier l'omission** plutôt que la retranscription.
- Vérifier les noms propres et les éléments sensibles
  dans **les fichiers et les messages de commit**.

## Hygiène des modifications Git

- Faire des modifications minimales et ciblées, et regrouper
  les changements cohérents dans un seul commit.
- Ne pas créer de succession de petits commits de corrections
  pour des détails qui pouvaient être traités avant publication.
- Ne jamais réécrire l'historique d'une branche partagée
  sans demande explicite ; si une correction de confidentialité
  l'exige, vérifier le périmètre et les risques avant d'agir.
- Une réécriture d'historique public ne garantit pas
  la disparition des anciens objets Git ou caches : ne pas
  promettre l'effacement complet.
- Après écriture, vérifier la branche et le contenu effectivement
  publiés avant de confirmer le résultat.

## Sources de données

- `profile.md` : profil, capacités, habitudes et objectifs.
- `data/runs/` : sorties d'entraînement réalisées.
- `data/races/` : compétitions et résultats officiels.
- `data/tests/` : tests de terrain.
- `plans/` : plans d'entraînement (lorsqu'ils existent).

Les dossiers de données seront ajoutés progressivement.

Lire le profil et les activités récentes avant de proposer
un programme ou d'interpréter une nouvelle séance.

## Fiabilité des données

- Distinguer mesures, déclarations, estimations et hypothèses.
- Ne jamais inventer une mesure absente.
- Distinguer séances réalisées et séances prévues.
- Conserver les observations historiques datées.
- Signaler les contradictions entre sources.
- Privilégier les temps officiels pour les compétitions,
  tout en conservant les mesures GPS séparément.
- Pour les activités sportives, retenir par défaut la ceinture thoracique Garmin HRM 200 comme source de la FC, quel que soit l'appareil d'enregistrement ou l'application (règle confirmée le 3 décembre 2026), sauf indication contraire du coureur ou donnée explicite contradictoire. Lorsqu'un fichier FIT est fourni, vérifier systématiquement le capteur cardiaque dans les métadonnées (messages `device_info` : fabricant, produit, type de capteur et connexion, ainsi que les indications de source de la FC si disponibles). Documenter le résultat : identification confirmée, contradictoire ou non vérifiable. La présence d'un capteur dans le FIT ne prouve pas à elle seule qu'il a fourni chaque mesure ; en l'absence de preuve technique suffisante, conserver la provenance déclarée par défaut, sauf donnée contradictoire. Conserver les exceptions historiques documentées et ne pas appliquer cette règle aux mesures quotidiennes ou de repos.
- Tenir compte des limites du capteur cardiaque optique lorsqu'il est effectivement utilisé.
- Ne pas présenter la FCmax, la VMA, la VO2max ou les
  zones cardiaques estimées comme des mesures certaines.

## Analyse des entraînements

- Comparer les séances avec leur contexte : fatigue,
  récupération, dénivelé, météo, compétition récente.
- Tenir compte du volume hebdomadaire et des activités
  quotidiennes, notamment la marche.
- Distinguer charge cardiovasculaire et fatigue musculaire.
- Évaluer les progrès sur plusieurs séances, pas sur
  une seule mesure.
- Utiliser l'allure, la FC et le ressenti conjointement.
- Prendre les allures Campus Coach du plan actif, reprises dans le profil, comme références de travail prioritaires. Ne pas les minorer systématiquement par prudence ni les remplacer par des extrapolations de chronos passés (Daniels, Riegel) sans éléments concrets. Utiliser les séances, le ressenti, la FC et les conditions de course pour les confronter aux capacités réelles ; conserver les estimations concurrentes comme points de comparaison, non comme plafonds. Adapter la charge à la récupération et ne pas forcer une allure en cas de douleur ou d'effort excessif.
- Campus Coach adapte ses prescriptions chaque semaine selon les retours de difficulté en fin de séance (déclaration du coureur du 11 décembre 2026). Dater les références du profil et comparer chaque séance à la prescription qui lui est propre, en privilégiant la capture contemporaine ou les étapes de l'entraînement FIT lorsqu'elles sont disponibles. Ne pas remplacer rétroactivement les cibles historiques ni assimiler un changement de prescription à une évolution physiologique. Si la cible exacte manque, signaler cette limite.
- Ne pas imposer une cible cardiaque théorique si les
  sensations et les données réelles la contredisent.

## Recommandations d'entraînement

- Privilégier la régularité et la progression durable.
- Conserver une majorité d'entraînement facile.
- Éviter d'augmenter fortement volume et intensité
  simultanément.
- Adapter les séances à la récupération effective.
- En cas de douleur persistante, privilégier une réduction
  de charge et ne pas poser de diagnostic.
- Distinguer une proposition de séance d'une prescription.
- Expliciter les incertitudes et les compromis.

Les durées de séance incluent l'échauffement en courant,
sauf indication contraire.

## Organisation des données

- Un fichier Markdown par activité réellement effectuée.
- Noms de fichiers commençant par la date ISO (YYYY-MM-DD).
- Métadonnées structurées en YAML front matter.
- Unités cohérentes : km, secondes, bpm, mètres.
- Séparer les mesures du ressenti et de l'analyse.
- Ne pas modifier rétroactivement les données brutes
  pour les faire correspondre à une interprétation.

## Périmètre technique

Dépôt de données Markdown maintenu dans Git.
Pas de CI, de site web ou de GitHub Pages souhaités
sans demande explicite.
