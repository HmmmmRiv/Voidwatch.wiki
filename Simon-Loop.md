# VOIDWATCH — Plan de Gameplay

**Document de conception de la boucle de gameplay principale**

| | |
|---|---|
| **Version actuelle** | 0.1 |
| **Statut** | Brouillon initial |
| **Document parent** | voidwatch_gdd_fr.md (v0.1) |
| **Dernière mise à jour** | Avril 2026 |

---

## Changelog

### v0.1 — Avril 2026
- Première rédaction du document
- Définition de la boucle complète : appel d'offre → préparation → voyage → exploration POI → retour
- Système de trois ressources temporelles (carburant, énergie, consommables vitaux)
- Système d'appel d'offre à prix libre côté joueur
- Caméra principale type Signalis/Aliens DD avec overlay carte de vicinité
- Configuration vaisseau par sélection de modules (pas de reconfiguration physique)
- Définition de deux types de POI : exploration physique et phénomène observationnel
- Confirmation du modèle rogue-lite (persistance entre runs, pas de reset total)
- Trois types d'échecs de mission : partiel, total, abandon volontaire
- Liste ouverte des types de POI phénomène à détailler ultérieurement

---

## Sommaire

1. [Principes fondamentaux](#1-principes-fondamentaux)
2. [Phase 1 — Appel d'offre et acceptation](#2-phase-1--appel-doffre-et-acceptation)
3. [Phase 2 — Préparation de la mission](#3-phase-2--préparation-de-la-mission)
4. [Phase 3 — Voyage dans la vicinité](#4-phase-3--voyage-dans-la-vicinité)
5. [Phase 4 — Exploration d'un POI physique](#5-phase-4--exploration-dun-poi-physique)
6. [Phase 5 — Interaction avec un POI phénomène](#6-phase-5--interaction-avec-un-poi-phénomène)
7. [Phase 6 — Retour et débriefing](#7-phase-6--retour-et-débriefing)
8. [Système de ressources](#8-système-de-ressources)
9. [Échecs et conséquences](#9-échecs-et-conséquences)
10. [Questions ouvertes](#10-questions-ouvertes)

---

## 1. Principes fondamentaux

### 1.1 Vue caméra unifiée

Toute la phase active de mission (du décollage au retour) utilise la **même vue caméra** :

- **Vue principale** : intérieur du vaisseau, caméra fixe par compartiment, style Signalis / Aliens: Dark Descent. Vue isométrique ou top-down légèrement inclinée. La caméra change de compartiment quand l'équipage change de compartiment.
- **Overlay permanent** : panneau affiché en bas ou sur le côté de l'écran montrant la mini-carte de la vicinité spatiale en temps réel. Le joueur voit ce que les scanners du vaisseau détectent (brouillard de guerre actif).
- **Plein écran de la carte** : le joueur peut zoomer ou passer en plein écran sur la carte de vicinité quand il planifie un déplacement ou analyse l'environnement.

Cette unification de caméra permet une continuité émotionnelle complète : aucune transition de mode entre le voyage et l'exploration d'un POI. Quand l'équipage débarque dans un POI, la caméra suit naturellement.

### 1.2 Modèle rogue-lite

Voidwatch n'est pas un rogue-like strict. La persistance entre missions est forte :

- La station spatiale persiste avec ses améliorations.
- Le codex et les découvertes persistent.
- Les fonds de l'agence persistent (sauf en cas de faillite totale).
- Les équipages survivants persistent et conservent leur expérience.
- Les technologies débloquées persistent.

L'échec d'une mission individuelle, même catastrophique, ne remet jamais la partie à zéro. Le joueur perd un vaisseau, un équipage, du budget — mais il peut toujours préparer la mission suivante avec ce qui reste. Seule la faillite totale de l'agence représente une fin de partie possible, et même cette mécanique reste à affiner pour offrir des voies de redressement.

### 1.3 Une boucle de mission, six phases

Chaque mission suit le même cycle structurel, quelles que soient les variations narratives :

1. **Appel d'offre** — la société propose, le joueur soumet un prix.
2. **Préparation** — sélection du vaisseau, des modules, de l'équipage, du chargement.
3. **Voyage** — déplacement dans la vicinité, exploration libre, événements.
4. **Exploration POI** — physique (débarquement) ou phénomène (observation).
5. **Retour** — voyage de retour, parfois sous pression.
6. **Débriefing** — calcul du résultat, paiement, conséquences.

Le rythme global d'une mission complète est conçu pour tenir dans une session de jeu raisonnable (estimation : 45 minutes à 1h30 selon la profondeur d'exploration choisie par le joueur).

---

## 2. Phase 1 — Appel d'offre et acceptation

### 2.1 Réception d'un contrat

Depuis la station spatiale, le joueur consulte les contrats disponibles. Chaque contrat affiche :

- **L'objectif** : la nature de la mission (ex. : "Récupération de données sur l'épave du *Helios IX*").
- **La localisation** : une vicinité du système solaire (ex. : "Ceinture d'astéroïdes externe, secteur 14").
- **Informations préliminaires** : ce que la société sait déjà sur la cible et la zone. Souvent partielles, parfois trompeuses (la société peut ne pas tout dire), parfois absentes.
- **Échéance** : une limite temporelle pour livrer le résultat (en jours ou semaines en temps de jeu).

La société qui propose le contrat **ne fixe pas de prix**. Elle attend une offre du joueur.

### 2.2 Le système d'appel d'offre

Le joueur soumet le prix auquel il accepte de réaliser la mission. C'est le montant que la société paiera en cas de réussite.

**Avant de soumettre son offre, le joueur peut consulter :**

- Son inventaire de modules et d'équipements disponibles.
- L'état de ses vaisseaux dans le hangar.
- Son équipage disponible et leur état physique/psychologique.
- Les données de son codex sur la région ciblée (missions précédentes, anomalies connues).
- Le coût estimé des principaux postes (carburant pour atteindre la zone, salaires d'équipage standards, usure prévue).

**Le joueur ne peut pas consulter :**

- Le contenu exact des POI dans la vicinité (sauf si déjà découverts dans une mission précédente).
- Les événements aléatoires qui surviendront en route.
- Les imprévus mécaniques (dégradations, défaillances, rencontres).

### 2.3 Conséquences du prix soumis

Le prix soumis est accepté automatiquement par la société (pas de concurrents simulés en v0.1). La mission peut commencer.

À la fin de la mission, on compare le prix soumis aux coûts réels :

- **Prix soumis > coûts réels** : bénéfice pour l'agence. Le joueur a bien estimé ou s'est protégé.
- **Prix soumis = coûts réels** : opération neutre. Mission réalisée à l'équilibre.
- **Prix soumis < coûts réels** : perte sèche pour l'agence. Mission réalisée mais à perte.

Cette mécanique est la principale source de tension économique du jeu. Soumettre un prix trop bas pour gagner le contrat (geste rationnel à court terme) peut conduire à des pertes répétées. Soumettre un prix trop haut peut faire passer la mission pour absurde et, à terme (mécanique potentielle à confirmer en v0.2), dégrader la réputation auprès des sociétés.

> **Note de conception**
> L'absence de concurrents simulés en v0.1 simplifie l'implémentation. Une évolution v0.2 pourrait introduire des concurrents qui font aussi des offres, créant une vraie tension d'enchère. À discuter selon le scope.

---

## 3. Phase 2 — Préparation de la mission

Une fois le contrat accepté, le joueur configure son expédition depuis la station.

### 3.1 Sélection du vaisseau

En v0.1, le joueur dispose d'un châssis de vaisseau unique. La configuration physique (disposition des compartiments) n'est pas modifiable — c'est un choix de scope assumé pour cette version. Les évolutions futures (configurations physiques alternatives, plusieurs châssis) sont possibles mais hors v0.1.

### 3.2 Sélection des modules

Le joueur choisit les modules à embarquer dans la mission. Chaque module occupe un emplacement et a un coût (en énergie, en masse, ou les deux). Les modules sont divisés en catégories :

- **Modules de propulsion** : améliorent l'efficacité du carburant, la vitesse, la manœuvrabilité.
- **Modules de support vie** : améliorent la consommation de consommables vitaux, le recyclage, l'autonomie.
- **Modules de scanners** : étendent la portée de détection, révèlent plus d'informations sur les POI distants.
- **Modules de soin et confort** : améliorent la récupération psychologique, la santé physique de l'équipage en voyage.
- **Modules d'atelier** : permettent le craft d'objets pendant le voyage (consommables, kits de réparation, équipements).
- **Modules de stockage** : augmentent la capacité de cargo pour ramener du matériel des POI.
- **Modules de résistance** : blindage, protection radiations, isolation thermique pour environnements extrêmes.

Le joueur arbitre selon la mission. Une expédition vers Mercure privilégie l'isolation thermique. Une expédition longue privilégie le support vie. Une expédition de récupération privilégie le stockage.

### 3.3 Sélection de l'équipage

Le joueur choisit les membres d'équipage qui partent en mission, parmi le personnel disponible à la station. Chaque membre a :

- Un ou plusieurs **rôles** (pilote, ingénieur, médecin, scientifique, opérateur EVA).
- Un **état physique** actuel (santé, fatigue, exposition radiations cumulée).
- Un **état psychologique** actuel (stress, traumatismes passés, relations avec les autres membres).
- Une **expérience** accumulée sur les missions précédentes (compétences améliorées avec le temps).

La taille de l'équipage est limitée par le vaisseau. En v0.1, l'hypothèse de travail est quatre membres maximum par mission, à ajuster après prototypage.

### 3.4 Chargement initial

Le joueur définit ce qui est embarqué au départ : rations, consommables vitaux, kits médicaux, outils, équipements EVA, armes éventuelles. Tout chargement consomme du budget et de l'espace.

> **Question ouverte**
> Faut-il un système de "templates" de chargement préenregistrés pour les types de missions récurrentes, ou bien chaque mission impose-t-elle de tout recharger manuellement ? À trancher selon les retours de prototypage.

### 3.5 Validation et lancement

Une fois tous les choix faits, le joueur valide la mission. Le vaisseau quitte la station. La phase de voyage commence.

---

## 4. Phase 3 — Voyage dans la vicinité

### 4.1 Le système d'unités de temps

Le temps en mission est mesuré en **unités de temps** (UT). Une UT représente une durée abstraite (à calibrer en prototypage, hypothèse : 1 UT ≈ 1 heure de temps de jeu fictif).

**Le temps se consomme principalement par deux actions :**

- **Le déplacement** : chaque distance parcourue par le vaisseau consomme un nombre d'UT proportionnel. Hypothèse de travail : 10 000 km = 1 UT.
- **L'attente volontaire** : le joueur peut choisir d'attendre sur place pendant X UT.

**Pendant que le temps avance, toutes les activités de l'équipage progressent en parallèle :**

- Crafts en cours (un bandage qui prend 5 UT est terminé après 5 UT, peu importe que le vaisseau ait bougé ou non).
- Soins et repos de l'équipage.
- Réparations en cours.
- Recherches et analyses sur les données collectées.

Le voyage n'est jamais du temps perdu : c'est toujours une fenêtre productive que le joueur gère activement.

### 4.2 La carte de vicinité

La vicinité de la mission est une zone spatiale délimitée, semi-procédurale. Le joueur connaît dès le départ :

- La structure globale de la région (présence d'astéroïdes, de planètes naines, de bandes de débris, de phénomènes notables).
- Les POI majeurs détectés par les scanners longue portée de la station avant le départ.

Le joueur ne connaît pas :

- Les POI mineurs (révélés en s'approchant à portée du scanner du vaisseau).
- Les mouvements en cours des objets mobiles (astéroïdes en orbite, débris dérivants).
- Le contenu réel des POI (révélé seulement par l'exploration).

Les éléments mobiles ne sont visibles que dans la portée du scanner. Hors de cette portée, ils existent dans la simulation mais sont invisibles pour le joueur. Cela crée un brouillard de guerre dynamique.

### 4.3 Physique des éléments mobiles

Les objets standards de la vicinité (astéroïdes, lunes, débris) suivent une physique réelle simplifiée. Ils ont des orbites, des vitesses, des trajectoires. Cette physique :

- Donne un sentiment de monde vivant et indépendant du joueur.
- Crée des **fenêtres d'opportunité** : un POI peut être plus accessible à certains moments (alignement orbital, proximité momentanée).
- Crée des **menaces passives** : un astéroïde peut croiser la position du vaisseau, forçant un évitement ou un déplacement.

### 4.4 Mécanique de déplacement

Le déplacement du vaisseau dans la vicinité s'inspire de Mass Effect 2 (carte spatiale), mais avec la vue intérieure du vaisseau toujours visible en simultané.

Le joueur ouvre la carte de vicinité (en plein écran ou via l'overlay), sélectionne une destination, et le vaisseau s'y dirige automatiquement. Pendant le trajet :

- Le temps avance UT par UT.
- L'équipage continue ses activités en intérieur (le joueur peut basculer son attention sur la vue intérieure à tout moment).
- Les ressources sont consommées (voir Section 8).
- Les événements peuvent se déclencher (voir Section 4.6).

**Le trajet est interrompu automatiquement si :**

- Un événement nécessite l'attention du joueur (rencontre, anomalie, défaillance).
- Un membre d'équipage termine une action critique nécessitant une décision.
- Une ressource critique passe en dessous d'un seuil d'alerte.
- Le joueur l'interrompt manuellement.

### 4.5 Amarrage à un POI

Quand le vaisseau atteint un POI physique, l'amarrage n'est pas instantané. Le joueur doit :

- Choisir un point d'approche (sas principal, sas secondaire, brèche existante, surface libre).
- Effectuer une manœuvre d'approche (consomme du temps et un peu de carburant fin).
- Stabiliser la position relative.

Cette manœuvre n'est pas un mini-jeu de précision (calcul de trajectoire), mais elle prend en compte la nature physique de l'amarrage : un POI mobile (épave qui dérive) est plus complexe à amarrer qu'un POI stationnaire (station ancrée). Le joueur peut perdre des UT supplémentaires en cas de mauvais positionnement.

### 4.6 Événements de voyage

Pendant les phases de déplacement, des événements peuvent survenir. Ils sont conçus pour briser la monotonie et créer des dilemmes de gestion. Quelques exemples (liste non exhaustive, à étoffer en v0.2) :

- **Détection d'un signal mineur** : un POI imprévu est repéré à proximité. Détour possible.
- **Défaillance technique** : un système se dégrade, nécessite intervention.
- **Tempête de radiations** : opportunité de se mettre à l'abri ou de continuer en accumulant des dégâts.
- **Conflit d'équipage** : tension entre deux membres, intervention demandée.
- **Astéroïde en collision** : trajectoire à modifier en urgence.
- **Découverte fortuite** : l'équipage repère quelque chose d'étrange par hublot.

Le joueur décide à chaque fois : intervenir, ignorer, dévier, attendre. Pas de bonne réponse universelle.

### 4.7 Activités d'équipage pendant le voyage

L'équipage peut accomplir des actions productives pendant le voyage. Quelques types d'activités :

- **Craft** : fabrication d'objets utiles (kits médicaux, munitions si applicable, équipements de remplacement, consommables). Nécessite un module d'atelier et des matières premières.
- **Repos** : récupération de fatigue et de stress.
- **Soins** : un médecin peut soigner les blessés ou suivre un état psychologique.
- **Analyse** : un scientifique peut traiter des données collectées (codex, recherches en cours).
- **Maintenance** : un ingénieur peut entretenir préventivement les systèmes (réduit les défaillances aléatoires).
- **Entraînement** : un membre peut s'entraîner pour gagner de l'expérience dans un rôle.

Chaque activité prend un nombre d'UT défini. Le joueur planifie les activités, le temps s'écoule pendant le voyage, et tout progresse en parallèle.

---

## 5. Phase 4 — Exploration d'un POI physique

Une fois amarré à un POI physique (épave, station abandonnée, base sur planète, etc.), l'équipage débarque. La caméra suit naturellement — pas de transition.

### 5.1 Sélection de l'équipe de débarquement

Le joueur choisit qui descend et qui reste à bord. Au minimum, un pilote idéalement reste au vaisseau. La taille de l'équipe de débarquement dépend des combinaisons disponibles et de la mission.

Chaque membre de l'équipe de débarquement a un **inventaire personnel limité** par sa combinaison. Le joueur choisit l'équipement individuel :

- Armes (si applicable selon la mission).
- Outils (coupe, scanner, perceuse).
- Consommables (kits médicaux, oxygène de secours).
- Contenants pour ramener des objets.

### 5.2 EVA et transit

Selon le point d'amarrage, l'équipe transite en EVA (sortie extra-véhiculaire) ou directement par sas pressurisé. L'EVA est plus tendue : oxygène limité, dérive possible, équipage vulnérable.

### 5.3 Exploration compartiment par compartiment

L'intérieur du POI est exploré compartiment par compartiment. Chaque compartiment ne révèle son contenu qu'à l'entrée. Certaines caractéristiques par compartiment :

- **Pressurisation** : pressurisé (l'équipage peut retirer le casque, économie d'oxygène) ou dépressurisé (oxygène consommé en continu).
- **Énergie** : présence ou absence d'énergie résiduelle (lumières, systèmes, dangers électriques).
- **Stabilité** : structure intacte ou risque d'effondrement, fuites, débris flottants.
- **Contenu** : ressources, indices narratifs (journaux, corps, objets personnels), équipements à récupérer.

### 5.4 Trois registres possibles par POI

L'imprévisibilité est un principe central. Un POI peut appartenir à l'un de ces trois registres, sans que le joueur le sache avant exploration :

- **Environnemental seul** : la menace est l'environnement (décompression, radiations, structures instables, équipements défaillants). Pas de créatures, pas d'ennemis. Registre Outer Wilds. Tension de gestion et de prudence.
- **Présences ambigües** : quelque chose existe, mais on ne sait pas si c'est hostile, conscient, ou simplement présent. Mécaniques d'évitement et de furtivité. Registre Signalis sans les combats.
- **Menaces actives** : créatures hostiles, intelligences agressives, défenses automatisées encore actives. Mécanique de combat tactique. Registre Aliens: Dark Descent.

Le joueur ne sait pas à quoi s'attendre avant d'entrer. Un POI peut être totalement vide. Un autre, en apparence similaire, peut grouiller. L'information préliminaire de la société peut être trompeuse ou incomplète.

> **Note de conception**
> Cette imprévisibilité doit être équilibrée : si chaque POI est totalement aléatoire, le joueur ne peut jamais préparer. Il faut des indices subtils (lectures de scanner, données de la société, codex de missions précédentes) qui orientent sans révéler.

### 5.5 Évènements et décisions dans les POI

Au cours de l'exploration, le joueur prend des décisions tactiques constantes :

- Forcer une porte verrouillée (consomme du temps et du matériel) ou chercher une autre voie.
- Réactiver une console (révèle des informations mais peut alerter des choses).
- Récupérer un objet lourd (occupe de l'inventaire et ralentit le porteur).
- Diviser l'équipe pour couvrir plus de terrain (plus rapide, plus risqué).
- Reculer face à une situation incertaine ou pousser plus loin.

### 5.6 L'évènement central

Chaque POI majeur contient un **moment-pivot**, narratif ou mécanique :

- Découverte clé (objectif du contrat atteint).
- Incident qui change la situation (fuite, menace réveillée, porte qui se ferme derrière l'équipe).
- Révélation narrative (lien avec le codex, fil caché).

### 5.7 Extraction

Le retour vers le sas du vaisseau est souvent plus tendu que l'entrée :

- Les ressources sont entamées.
- Le stress de l'équipage est monté.
- Parfois quelque chose suit l'équipe.
- Les compartiments traversés peuvent avoir changé d'état en l'absence de l'équipe.

### 5.8 Durée d'une exploration

Estimation de design : 15 à 45 minutes en temps réel selon l'approche du joueur. Un joueur en "speedrun" tactique peut sortir en 15 minutes avec l'objectif. Un joueur qui explore tout, lit tout, fouille tout, peut y passer 45 minutes.

---

## 6. Phase 5 — Interaction avec un POI phénomène

Certains POI ne sont pas explorables physiquement. L'équipage ne débarque pas. Le vaisseau lui-même devient l'instrument d'exploration.

### 6.1 Types de POI phénomène (liste ouverte)

Les types suivants sont identifiés comme pertinents et seront détaillés dans des versions ultérieures du document. La liste reste ouverte à discussion d'équipe :

- **Trou noir** : zone de gravité extrême, dilatation temporelle, hallucinations.
- **Géant gazeux** : descente atmosphérique impossible, exploration des nuages, tempêtes.
- **Étoile à neutrons** : radiations extrêmes, observation à distance, signaux étranges.
- **Champ d'astéroïdes dense** : navigation comme exploration, ressources nombreuses, dangers de collision.
- **Nuage de gaz inconnu** : traversée comme épreuve, contamination possible, phénomènes optiques.
- **Anomalie spatiotemporelle** : gameplay à inventer (lien avec le fil caché du GDD principal).

### 6.2 Principes communs aux POI phénomène

Sans entrer dans le détail spécifique de chaque type (réservé aux versions ultérieures), tous les POI phénomène partagent quelques principes :

- **Le vaisseau est l'instrument**. Pas de débarquement, pas d'EVA. Toute l'interaction se fait depuis l'intérieur du vaisseau.
- **Le positionnement est critique**. Le vaisseau doit se placer à des distances précises, parfois dans des zones étroites où trop près = danger, trop loin = inefficace.
- **Les ressources et le temps sont compressés**. Les phénomènes ont des fenêtres d'observation limitées, ou imposent des contraintes temporelles particulières (dilatation, fluctuations).
- **L'équipage participe activement**. Calibrage d'instruments, déploiement de sondes, analyses en temps réel, gestion de défaillances induites par le phénomène.
- **L'horreur peut arriver à bord**. Près d'un trou noir, dans un nuage inconnu, le vaisseau lui-même devient le terrain d'évènements étranges (lectures impossibles, comportements de membres d'équipage perturbés, anomalies sensorielles).

> **Note de conception**
> Le détail du gameplay pour chaque type de POI phénomène sera ajouté en v0.2 ou plus tard, après discussion d'équipe. L'objectif de v0.1 est d'établir la boucle générale, pas d'exhaustivité par type de phénomène.

---

## 7. Phase 6 — Retour et débriefing

### 7.1 Voyage de retour

Le retour vers la station spatiale utilise les mêmes mécaniques que le voyage aller (Section 4). Différences notables :

- Les ressources sont entamées : le joueur a moins de marge.
- L'équipage peut être blessé ou traumatisé : certaines activités sont indisponibles.
- Le vaisseau peut être endommagé : certains modules ne fonctionnent plus à pleine capacité.
- Des évènements de voyage peuvent toujours survenir.

Le retour est souvent plus tendu que l'aller, ce qui crée un arc émotionnel naturel.

### 7.2 Arrivée à la station

Une fois à la station, la phase active de mission se termine. La caméra et l'interface basculent en mode station (interface de gestion classique).

### 7.3 Débriefing automatique

Le système calcule et présente :

- **Objectif contractuel** : réussi, partiellement réussi, échoué, abandonné.
- **Paiement reçu** : selon le prix soumis et la complétion de l'objectif.
- **Coûts réels** : carburant, consommables, modules endommagés, salaires, etc.
- **Bilan financier** : bénéfice, équilibre ou perte.
- **Découvertes** : nouveaux POI dans le codex, anomalies, données scientifiques, indices narratifs.
- **État de l'équipage** : santé physique, état psychologique, traumatismes acquis.
- **Réputation** : variation auprès des sociétés et institutions concernées.

### 7.4 Intégration dans la station

Tout ce qui revient de mission est intégré à la station :

- Matériel rapporté → entrepôts.
- Données → codex.
- Équipage blessé → infirmerie.
- Équipage traumatisé → aile psychiatrique.
- Vaisseau endommagé → docks de réparation.

Le joueur peut ensuite préparer la mission suivante.

---

## 8. Système de ressources

Trois ressources temporelles distinctes structurent la gestion en mission. Toutes peuvent être améliorées par des modules ou par des choix tactiques, mais aucune n'est infinie.

### 8.1 Carburant (delta-v)

- **Se consomme** : par déplacement uniquement (proportionnel à la distance et à la vitesse).
- **Effet de la pénurie** : le vaisseau ne peut plus manœuvrer librement, doit utiliser des trajectoires économes (lentes), peut ne plus pouvoir rentrer.
- **Recharge** : à la station uniquement (pas de ravitaillement en mission en v0.1).
- **Modules associés** : moteurs efficients, réservoirs étendus.

### 8.2 Énergie (réacteur)

- **Se consomme** : par passage du temps, indépendamment du déplacement. Alimente les systèmes vitaux (oxygène, chauffage, gravité, scanners, communications, lumières).
- **Effet de la pénurie** : systèmes secondaires coupés progressivement (lumières en premier, puis confort, puis vital). À zéro = vaisseau mort.
- **Recharge** : à la station, ou potentiellement par récupération de ressources sur certains POI (à confirmer en v0.2).
- **Modules associés** : réacteurs plus efficaces, systèmes économes, panneaux solaires (si proche du Soleil).

### 8.3 Consommables vitaux (oxygène, nourriture, eau)

- **Se consomme** : par passage du temps, proportionnellement à la taille de l'équipage à bord. Un équipage de quatre consomme deux fois plus que deux personnes.
- **Effet de la pénurie** : santé physique de l'équipage qui se dégrade rapidement. Mort par étouffement, déshydratation ou famine en cas d'épuisement total.
- **Recharge** : à la station, par recyclage interne (avec modules adéquats), par récupération sur certains POI.
- **Modules associés** : recyclage, hydroponie, support vie étendu.

### 8.4 Interactions entre ressources

Ces trois ressources interagissent :

- Le recyclage des consommables nécessite de l'énergie.
- Les scanners (qui détectent les POI) consomment de l'énergie.
- Un voyage long consomme du carburant et de l'énergie.
- Une attente sur place consomme énergie et consommables, mais pas de carburant.

Le joueur doit constamment arbitrer entre ces trois dimensions.

---

## 9. Échecs et conséquences

### 9.1 Trois types d'échec de mission

**Échec partiel** : l'équipage rentre vivant, mais l'objectif contractuel n'est pas rempli.
- Pas de paiement contractuel.
- Le matériel et les données récupérés hors-objectif sont conservés.
- Pénalité de réputation modérée.
- Le joueur peut tenter une nouvelle mission.

**Échec total** : l'équipage et/ou le vaisseau sont perdus.
- Perte du vaisseau (à reconstruire ou racheter).
- Perte de l'équipage embarqué (avec impact narratif et émotionnel — voir Mur des Disparus dans le GDD).
- Perte du matériel embarqué.
- Pénalité de réputation lourde.
- L'agence peut continuer si elle a d'autres vaisseaux et d'autres équipages disponibles.

**Abandon volontaire** : le joueur rentre avant d'avoir tenté l'objectif.
- Pas de paiement contractuel.
- Tout le matériel et l'équipage rentrent intacts.
- Pénalité de réputation légère (la société comprend la prudence mais n'aime pas le manque de résultat).
- Aucune perte critique.

### 9.2 Pas de game over par mission

Conformément au modèle rogue-lite, aucun échec individuel ne termine la partie. Même un échec total laisse l'agence avec sa station, ses fonds restants, ses autres vaisseaux et équipages, et son codex. Le joueur peut toujours reprendre.

### 9.3 Faillite totale de l'agence (à affiner)

La seule mécanique pouvant représenter une fin de partie est la faillite totale de l'agence : plus de fonds, plus de vaisseau opérationnel, plus d'équipage. Même cette situation devrait offrir des voies de redressement (contrat de sauvetage, prêt institutionnel, vente de modules, etc.) plutôt qu'un game over sec.

La conception précise de cette mécanique est à définir dans une version ultérieure.

---

## 10. Questions ouvertes

Liste des points identifiés mais non tranchés dans cette version. Chaque point sera abordé dans une discussion future et intégré dans une version ultérieure du document.

### 10.1 Système d'enchères concurrentielles

Faut-il introduire des concurrents simulés qui font aussi des offres sur les contrats ? Cela ajoute de la tension d'enchère mais complexifie l'implémentation. À discuter pour v0.2.

### 10.2 Templates de chargement

Faut-il permettre au joueur de préenregistrer des configurations de chargement type, ou bien chaque mission nécessite-t-elle une configuration manuelle ? À trancher après prototypage.

### 10.3 Gameplay détaillé des POI phénomène

Le gameplay spécifique de chaque type de POI phénomène (trou noir, géant gazeux, étoile à neutrons, etc.) reste à concevoir. À traiter en discussions ouvertes avec l'équipe.

### 10.4 Ennemis et hostilités

Pour le moment, pas de système d'ennemis hostiles défini. Les POI peuvent contenir des menaces actives, mais leur nature précise (créatures, défenses automatisées, autres) et le système de combat associé restent à concevoir.

### 10.5 Mécanique de faillite totale

Conditions exactes, voies de redressement possibles, conséquences sur la sauvegarde. À définir dans une version ultérieure.

### 10.6 Calibrage des unités de temps

L'hypothèse "1 UT ≈ 1 heure fictive, 10 000 km = 1 UT" est arbitraire et devra être ajustée par prototypage selon le rythme réel souhaité.

### 10.7 Taille de l'équipage

L'hypothèse de quatre membres maximum par mission est à confirmer ou ajuster selon les contraintes de design et de performance.

### 10.8 Reconfiguration physique du vaisseau

Reportée explicitement à plus tard. Pourrait être réintégrée si le scope le permet en v0.3 ou ultérieurement.

---

*— Fin du document v0.1 —*
