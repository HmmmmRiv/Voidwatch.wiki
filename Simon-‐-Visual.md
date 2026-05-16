# VOIDWATCH — Annexes Visuelles

**Schémas et diagrammes complémentaires au Plan de Gameplay**

| | |
|---|---|
| **Version actuelle** | 0.1 |
| **Statut** | Brouillon initial |
| **Document parent** | voidwatch_gameplay_loop_fr.md (v0.1) |
| **Dernière mise à jour** | Avril 2026 |

---

## Changelog

### v0.1 — Avril 2026
- Première rédaction des annexes visuelles
- Sept schémas couvrant les principaux systèmes du plan de gameplay
- Mélange Mermaid (diagrammes de flux et systémiques) et SVG (schémas spatiaux et mockups)

---

## Sommaire

1. [Schéma 1 — Boucle de mission complète](#schéma-1--boucle-de-mission-complète)
2. [Schéma 2 — Système d'appel d'offre](#schéma-2--système-dappel-doffre)
3. [Schéma 3 — Vue caméra principale et overlay](#schéma-3--vue-caméra-principale-et-overlay)
4. [Schéma 4 — Carte de vicinité avec brouillard de guerre](#schéma-4--carte-de-vicinité-avec-brouillard-de-guerre)
5. [Schéma 5 — Flux des trois ressources temporelles](#schéma-5--flux-des-trois-ressources-temporelles)
6. [Schéma 6 — Les trois registres de POI](#schéma-6--les-trois-registres-de-poi)
7. [Schéma 7 — Arbre des modules de vaisseau](#schéma-7--arbre-des-modules-de-vaisseau)

---

## Schéma 1 — Boucle de mission complète

**Type** : Diagramme de flux (Mermaid)
**Référence** : Section 1.3 du plan de gameplay
**Objectif** : Vue d'ensemble des six phases d'une mission, leurs transitions et les chemins alternatifs.

```mermaid
flowchart TD
    Start([Joueur à la station]) --> P1[Phase 1<br/>Appel d'offre]
    P1 --> Bid{Joueur soumet<br/>un prix}
    Bid -->|Contrat accepté| P2[Phase 2<br/>Préparation]
    Bid -->|Joueur refuse<br/>le contrat| Start

    P2 --> Ship[Sélection vaisseau<br/>+ modules]
    Ship --> Crew[Sélection équipage]
    Crew --> Load[Chargement initial]
    Load --> Launch{Validation<br/>et lancement}

    Launch --> P3[Phase 3<br/>Voyage dans la vicinité]
    P3 --> Travel{Type<br/>de POI atteint?}

    Travel -->|POI physique| P4[Phase 4<br/>Exploration POI physique]
    Travel -->|POI phénomène| P5[Phase 5<br/>Interaction POI phénomène]
    Travel -->|Joueur abandonne| P6[Phase 6<br/>Retour et débriefing]

    P4 --> Outcome4{Résultat<br/>exploration}
    P5 --> Outcome5{Résultat<br/>observation}

    Outcome4 -->|Objectif atteint| P6
    Outcome4 -->|Échec partiel| P6
    Outcome4 -->|Échec total| Lost([Mission perdue<br/>équipage / vaisseau])
    Outcome5 -->|Données collectées| P6
    Outcome5 -->|Échec phénomène| P6

    P6 --> Debrief[Calcul résultat<br/>+ paiement<br/>+ conséquences]
    Debrief --> Start

    Lost --> Reset[Station continue<br/>autres équipages<br/>disponibles]
    Reset --> Start

    style Start fill:#e1f5ee,stroke:#0f6e56
    style P1 fill:#eaf3fb,stroke:#1a3a6b
    style P2 fill:#eaf3fb,stroke:#1a3a6b
    style P3 fill:#eaf3fb,stroke:#1a3a6b
    style P4 fill:#eaf3fb,stroke:#1a3a6b
    style P5 fill:#f5eefb,stroke:#4a1a6b
    style P6 fill:#eaf3fb,stroke:#1a3a6b
    style Lost fill:#faece7,stroke:#712b13
```

**Notes de lecture :**

- Les phases bleues sont les étapes "normales" d'une mission.
- La phase violette (POI phénomène) est volontairement distinguée pour marquer son caractère spécifique : pas de débarquement, observation depuis le vaisseau.
- Le chemin rouge (Mission perdue) ne ferme jamais la partie : la station continue d'exister, conformément au modèle rogue-lite.
- Toute mission, quelle que soit son issue, ramène le joueur à la station pour préparer la suivante.

---

## Schéma 2 — Système d'appel d'offre

**Type** : Diagramme de flux décisionnel (Mermaid)
**Référence** : Section 2 du plan de gameplay
**Objectif** : Détailler le processus de soumission de prix et ses conséquences économiques.

```mermaid
flowchart TD
    Contract[Contrat disponible<br/>Objectif + Localisation<br/>+ Infos préliminaires] --> Consult{Joueur consulte<br/>ses ressources}

    Consult --> Inventory[Inventaire modules<br/>+ vaisseaux]
    Consult --> CrewState[État équipage]
    Consult --> Codex[Données codex<br/>région ciblée]
    Consult --> Estimate[Estimation coûts<br/>standards]

    Inventory --> Decision{Joueur évalue<br/>et décide}
    CrewState --> Decision
    Codex --> Decision
    Estimate --> Decision

    Decision -->|Refuser| End1([Retour menu contrats])
    Decision -->|Soumettre prix| PriceSet[Joueur fixe<br/>son prix]

    PriceSet --> Auto[Acceptation auto<br/>par la société<br/>en v0.1]
    Auto --> Mission[Mission lancée]

    Mission --> MissionEnd{Mission<br/>terminée}

    MissionEnd --> Compare[Comparaison<br/>Prix soumis vs<br/>Coûts réels]

    Compare -->|Prix > Coûts| Profit([Bénéfice<br/>pour l'agence])
    Compare -->|Prix = Coûts| Neutral([Opération neutre])
    Compare -->|Prix < Coûts| Loss([Perte sèche<br/>pour l'agence])

    style Contract fill:#eaf3fb,stroke:#1a3a6b
    style Profit fill:#e1f5ee,stroke:#0f6e56
    style Neutral fill:#fff9e6,stroke:#8b6914
    style Loss fill:#faece7,stroke:#712b13
    style Auto fill:#f5f5f5,stroke:#888,stroke-dasharray: 5 5
```

**Notes de lecture :**

- L'étape d'acceptation automatique est représentée en pointillés : c'est une simplification v0.1. En v0.2 potentielle, des concurrents simulés pourraient introduire une vraie tension d'enchère.
- Les trois issues économiques (bénéfice/neutre/perte) sont le cœur de la mécanique de tension du jeu.
- Refuser un contrat est toujours une option valide et n'a pas de conséquence négative directe (peut-être une variation de réputation à définir en v0.2).

---

## Schéma 3 — Vue caméra principale et overlay

**Type** : Mockup d'interface (SVG)
**Référence** : Section 1.1 du plan de gameplay
**Objectif** : Illustrer la disposition de l'écran pendant la phase active de mission.

<img width="960" height="600" alt="ui" src="https://github.com/user-attachments/assets/f6e834c3-5aea-4ca8-8240-f63ab574a30c" />

**Notes de lecture :**

- La vue principale (en gros, à gauche) montre toujours l'intérieur du vaisseau avec ses compartiments visibles et l'équipage dedans.
- L'overlay carte (en haut à droite) est toujours présent en miniature pendant la phase active. Cliquable pour passer en plein écran.
- Le panneau équipage (en bas à droite) donne un statut rapide de chaque membre, ainsi que des trois ressources principales.
- La barre temps (en bas) indique l'avancement temporel et les activités en cours.
- Code couleur : bleu pour les états normaux, ambre pour les états d'alerte, rouge pour les états critiques.

---

## Schéma 4 — Carte de vicinité avec brouillard de guerre

**Type** : Schéma spatial conceptuel (SVG)
**Référence** : Section 4.2 du plan de gameplay
**Objectif** : Illustrer le système de visibilité, le brouillard de guerre actif et les différents types d'objets dans une vicinité.

<img width="960" height="600" alt="fog-of-war" src="https://github.com/user-attachments/assets/889d1628-54d4-4591-b5dc-104507247708" />

**Notes de lecture :**

- Le vaisseau du joueur est au centre, entouré de sa zone de portée scanner (cercle pointillé bleu).
- Les **POI majeurs** (carrés ambre) sont connus depuis la station avant le départ, donc visibles même hors portée.
- Les **POI mineurs** (cercles verts) ne sont visibles que dans la portée du scanner. Ceux qui existent en dehors sont représentés en transparence pour la documentation, mais le joueur ne les voit pas en jeu.
- Les **astéroïdes mobiles** suivent une physique réelle (flèches rouges = vecteurs de mouvement). Hors portée, ils existent dans la simulation mais sont invisibles.
- Le brouillard de guerre est donc **double** : structurel (la structure globale est connue) et dynamique (les éléments mobiles et les POI mineurs ne sont révélés qu'en se rapprochant).

---

## Schéma 5 — Flux des trois ressources temporelles

**Type** : Diagramme systémique (Mermaid)
**Référence** : Section 8 du plan de gameplay
**Objectif** : Visualiser comment les trois ressources (carburant, énergie, consommables) se consomment et interagissent.

```mermaid
flowchart LR
    Time[⏱ Passage du temps<br/>1 UT] --> EnergyUse[Consommation Énergie<br/>par UT]
    Time --> SuppliesUse[Consommation Vivres<br/>par UT × taille équipage]

    Movement[🚀 Déplacement<br/>10 000 km] --> FuelUse[Consommation Carburant<br/>par distance]
    Movement --> Time

    EnergyUse --> EnergyTank[(Réserve Énergie)]
    FuelUse --> FuelTank[(Réserve Carburant)]
    SuppliesUse --> SuppliesTank[(Réserve Vivres)]

    EnergyTank -->|Alimente| LifeSupport[Support vie<br/>Oxygène, chauffage, gravité]
    EnergyTank -->|Alimente| Scanners[Scanners<br/>Détection POI]
    EnergyTank -->|Alimente| Recycling[Recyclage<br/>Vivres]
    EnergyTank -->|Alimente| Comms[Communications]

    Recycling -.->|Régénère partiellement| SuppliesTank

    FuelTank -->|Permet| MovementCap{Capacité<br/>de mouvement}
    EnergyTank -->|Permet| SystemsCap{Capacité<br/>systèmes vitaux}
    SuppliesTank -->|Permet| CrewCap{Survie<br/>équipage}

    MovementCap -.->|Si épuisé| Stranded[🚨 Vaisseau bloqué]
    SystemsCap -.->|Si épuisé| DeadShip[🚨 Vaisseau mort]
    CrewCap -.->|Si épuisé| CrewDeath[🚨 Mort équipage]

    style Time fill:#fff9e6,stroke:#8b6914
    style Movement fill:#eaf3fb,stroke:#1a3a6b
    style FuelTank fill:#e1f5ee,stroke:#0f6e56
    style EnergyTank fill:#faeeda,stroke:#633806
    style SuppliesTank fill:#f5eefb,stroke:#4a1a6b
    style Stranded fill:#faece7,stroke:#712b13
    style DeadShip fill:#faece7,stroke:#712b13
    style CrewDeath fill:#faece7,stroke:#712b13
```

**Notes de lecture :**

- Les **trois réserves** (carburant, énergie, vivres) sont représentées comme des stocks finis avec leurs sources de consommation distinctes.
- Le **déplacement** est la seule action qui consomme du carburant, mais il consomme aussi du temps, qui à son tour consomme énergie et vivres.
- L'**énergie** est la ressource pivot : elle alimente les systèmes vitaux mais aussi le recyclage qui permet de régénérer partiellement les vivres.
- Chaque épuisement total mène à un état de crise distinct, ce qui force le joueur à arbitrer en permanence entre les trois dimensions.
- Le recyclage (ligne pointillée) montre la dépendance circulaire : moins d'énergie = moins de recyclage = plus de consommation nette de vivres.

---

## Schéma 6 — Les trois registres de POI

**Type** : Tableau comparatif visuel (SVG)
**Référence** : Section 5.4 du plan de gameplay
**Objectif** : Comparer les trois registres possibles pour un POI physique selon leurs caractéristiques de gameplay et de tension.

<img width="1000" height="600" alt="poi-register" src="https://github.com/user-attachments/assets/b2081b05-da8e-4ab5-9480-4250b666be3c" />


**Notes de lecture :**

- Les trois registres sont **mutuellement exclusifs pour un POI donné** : un POI appartient à l'un des trois, pas à plusieurs simultanément (sauf cas exceptionnels narratifs).
- Le **registre n'est pas révélé avant l'exploration**. Les informations préliminaires de la société peuvent orienter mais pas confirmer. C'est la base de l'imprévisibilité.
- **Équilibre de design important** : il faut que les indices subtils (codex, scanners, contexte) permettent au joueur d'estimer la probabilité d'être dans tel ou tel registre, sans révéler la réponse définitive. Sinon, soit le jeu devient injuste (préparation impossible), soit le jeu perd sa tension (préparation parfaite possible).
- La **distribution des registres** dans une partie doit être pensée : trop d'environnemental devient ennuyeux, trop de menaces actives devient un jeu de combat, trop de présences ambiguës dilue l'effet.

---

## Schéma 7 — Arbre des modules de vaisseau

**Type** : Arbre hiérarchique (Mermaid)
**Référence** : Section 3.2 du plan de gameplay
**Objectif** : Visualiser les catégories de modules disponibles et leurs effets principaux.

```mermaid
flowchart TD
    Ship[🚀 Châssis de vaisseau<br/>v0.1: configuration physique fixe] --> Cats{Catégories<br/>de modules}

    Cats --> Prop[⚙️ Propulsion]
    Cats --> Life[🫁 Support vie]
    Cats --> Scan[📡 Scanners]
    Cats --> Med[🏥 Soin et confort]
    Cats --> Work[🔧 Atelier]
    Cats --> Store[📦 Stockage]
    Cats --> Resist[🛡️ Résistance]

    Prop --> Prop1[Moteurs efficients<br/>Réduit conso carburant]
    Prop --> Prop2[Réservoirs étendus<br/>Augmente capacité carburant]
    Prop --> Prop3[Manœuvrabilité fine<br/>Amarrage facilité]

    Life --> Life1[Recyclage<br/>Régénère vivres]
    Life --> Life2[Support étendu<br/>Réduit conso vivres]
    Life --> Life3[Hydroponie<br/>Production lente vivres]

    Scan --> Scan1[Portée longue<br/>Élargit zone détection]
    Scan --> Scan2[Précision<br/>Plus d'infos par POI]
    Scan --> Scan3[Analyse passive<br/>Détection anomalies]

    Med --> Med1[Infirmerie de bord<br/>Soin physique]
    Med --> Med2[Espace détente<br/>Récup. psychologique]
    Med --> Med3[Cryo-suspension<br/>Récup. profonde longue]

    Work --> Work1[Atelier basique<br/>Crafts simples]
    Work --> Work2[Atelier avancé<br/>Crafts complexes]
    Work --> Work3[Imprimerie 3D<br/>Production pièces]

    Store --> Store1[Cargo standard<br/>Capacité moyenne]
    Store --> Store2[Cargo étendu<br/>Grande capacité]
    Store --> Store3[Stase<br/>Échantillons biologiques]

    Resist --> Resist1[Blindage<br/>Protection physique]
    Resist --> Resist2[Iso. radiations<br/>Étoiles, trous noirs]
    Resist --> Resist3[Iso. thermique<br/>Mercure, géants gazeux]

    style Ship fill:#1a1a2e,color:#fff,stroke:#4a90d9
    style Cats fill:#eaf3fb,stroke:#1a3a6b
    style Prop fill:#e1f5ee,stroke:#0f6e56
    style Life fill:#e1f5ee,stroke:#0f6e56
    style Scan fill:#e1f5ee,stroke:#0f6e56
    style Med fill:#e1f5ee,stroke:#0f6e56
    style Work fill:#e1f5ee,stroke:#0f6e56
    style Store fill:#e1f5ee,stroke:#0f6e56
    style Resist fill:#e1f5ee,stroke:#0f6e56
```

**Notes de lecture :**

- Les sept catégories sont définies dans le plan de gameplay (Section 3.2). Chaque catégorie contient **plusieurs modules concrets** dont les effets diffèrent.
- Les modules listés ici sont des **exemples illustratifs**. La liste exacte des modules disponibles sera affinée lors du design détaillé en v0.2 ou plus tard.
- Chaque module a un **coût** (en énergie, en masse, en argent à l'achat) et occupe un emplacement sur le vaisseau. Le joueur arbitre selon la mission.
- En v0.1, la configuration physique du vaisseau (disposition des compartiments) n'est pas modifiable. Seul le choix des modules à installer dans les emplacements existants l'est.
- Évolution future possible : système d'amélioration / niveaux pour chaque module (T1, T2, T3) pour ajouter une dimension de progression à long terme.

---

## Notes sur le rendu

### Mermaid
Les diagrammes Mermaid (schémas 1, 2, 5, 7) sont rendus nativement par GitHub dans les wikis et les fichiers markdown. Aucune configuration nécessaire. Pour modifier un diagramme, éditer directement le code dans le bloc ` ```mermaid `.

### SVG inline
Les schémas SVG (schémas 3, 4, 6) sont rendus nativement par GitHub dans les fichiers markdown du wiki. Les modifications nécessitent d'éditer le code SVG directement, ce qui demande plus d'effort que Mermaid mais offre un contrôle visuel complet.

### Évolution
Comme le document parent, ces annexes sont vivantes. Chaque mise à jour de version du plan de gameplay peut nécessiter une mise à jour correspondante des schémas. Le changelog en haut suit ces évolutions.

---

*— Fin du document v0.1 —*
