# Fiabilité d'une porte d'accès voyageurs de TGV : de l'AMDEC à la RCM

[English](README.md) | **Français**

> **En une phrase :** j'ai démonté « sur le papier » une porte de train, composant par composant, pour lister tout ce qui peut tomber en panne, puis j'ai mesuré sa fiabilité sur 3 ans d'historique de pannes, calculé le risque d'ouverture en marche et construit le plan de maintenance qui en découle.

Projet d'apprentissage en sûreté de fonctionnement ferroviaire (RAMS). La porte, la flotte et les données de pannes sont **fictives**, mais la démarche est celle utilisée dans l'industrie (EN 50126, EN 14752, IEC 60812).

| En chiffres | |
|---|---|
| Sous-ensembles / composants analysés | 7 / 22 |
| Fonctions étudiées | 13 (1 principale, 12 contraintes) |
| Modes de défaillance identifiés | **128** |
| Modes potentiellement mortels (gravité 4) | 43 |
| Modes nécessitant une action | 60 |
| Pannes du REX (fictives) confrontées à l'analyse | 334 sur 3 ans, 30 rames, 480 portes |
| Risque d'ouverture en marche calculé | **1,24 × 10⁻⁷ par heure et par porte** (objectif : 10⁻⁹) |

---

## Sommaire

1. [Le parcours en un coup d'œil](#1-le-parcours-en-un-coup-dœil)
2. [La porte étudiée](#2-la-porte-étudiée)
3. [AMDEC : ce qui peut tomber en panne](#3-amdec--ce-qui-peut-tomber-en-panne)
4. [Confrontation aux données de pannes (REX)](#4-confrontation-aux-données-de-pannes-rex)
5. [Weibull et Kaplan-Meier : comment les pièces vieillissent](#5-weibull-et-kaplan-meier--comment-les-pièces-vieillissent)
6. [Arbre de défaillance : le risque d'ouverture en marche](#6-arbre-de-défaillance--le-risque-douverture-en-marche)
7. [Diagrammes de fiabilité : où agir en premier](#7-diagrammes-de-fiabilité--où-agir-en-premier)
8. [RCM : le plan de maintenance](#8-rcm--le-plan-de-maintenance)
9. [Conclusions](#9-conclusions)
10. [Limites et suite du projet](#10-limites-et-suite-du-projet)
11. [Compétences mobilisées](#11-compétences-mobilisées)
12. [Fichiers](#12-fichiers)

---

## 1. Le parcours en un coup d'œil

Chaque étape répond à une question et nourrit la suivante.

```mermaid
flowchart LR
    A["AMDEC<br/>Que peut-il arriver ?"] --> B["REX<br/>Que se passe-t-il vraiment ?"]
    B --> C["Weibull / Kaplan-Meier<br/>Comment les pièces vieillissent-elles ?"]
    B --> D["Arbre de défaillance<br/>Quel est le risque d'accident ?"]
    B --> E["Diagrammes de fiabilité<br/>Quel bloc pèse le plus ?"]
    C --> F["RCM<br/>Quelle maintenance, à quel rythme ?"]
    D --> F
    E --> F
```

---

## 2. La porte étudiée

Une porte latérale d'accès voyageurs de TGV, de type **louvoyante-coulissante** : à l'ouverture, les vantaux sortent d'abord légèrement vers l'extérieur (ils « louvoient »), puis glissent le long de la caisse. Fermée, la porte est dans le plan de la caisse, ce qui la rend étanche et aérodynamique à 300 km/h.

![Schéma de la porte](images/schema_porte.svg)

*Si le schéma ne s'affiche pas : [version PNG](images/schema_porte.png).*

**Ce qu'on redoute le plus :** qu'une porte s'ouvre pendant que le train roule et qu'un voyageur tombe. Le train possède une « **boucle portes fermées** » : un circuit électrique qui ne laisse partir le train que si toutes les portes indiquent « fermée et verrouillée ».

| Inclus dans le périmètre | Exclu (interfaces) |
|---|---|
| Mécanisme, vantaux, verrous, calculateur de porte (DCU), capteurs, marchepied, câblage propre à la porte | Informatique centrale du train (TCMS), production d'énergie du train, caisse, quai, logiciel interne du DCU (vu comme une boîte noire) |

**Situations étudiées :** train en marche, arrêt à quai (ouverture, échange, fermeture, départ), urgence (évacuation, incendie, perte d'énergie), accident, maintenance.

---

## 3. AMDEC : ce qui peut tomber en panne

> **En bref**
> - **Méthode :** analyse fonctionnelle (diagramme pieuvre), décomposition en 22 composants, matrice fonctions × composants, puis cotation gravité × occurrence × détection selon l'IEC 60812.
> - **Résultat clé :** 128 modes de défaillance, dont 43 potentiellement mortels et 60 qui demandent une action.
> - **Ce que j'en conclus :** les risques majeurs viennent des **défaillances cachées** (capteur qui dit « verrouillé » à tort, détection d'obstacle inopérante), que rien ne signale avant l'accident.

### 3.1 De quoi est faite la porte

La porte est découpée en **7 sous-ensembles** et **22 composants**. Une ligne de l'AMDEC parle toujours d'un seul composant.

```mermaid
graph LR
    P["Porte d'accès voyageurs"]
    P --> C1["C1 Mécanisme d'entraînement"]
    P --> C2["C2 Vantaux et étanchéité"]
    P --> C3["C3 Verrouillage et condamnation"]
    P --> C4["C4 Contrôle et signalisation"]
    P --> C5["C5 Capteurs de sécurité"]
    P --> C6["C6 Marchepied mobile"]
    P --> C7["C7 Composants transverses"]
    C1 --> C11["C1.1 Actionneur (moteur)"]
    C1 --> C12["C1.2 Transmission (vis d'entraînement)"]
    C1 --> C13["C1.3 Bras de louvoiement et rails"]
    C2 --> C21["C2.1 Vantaux"]
    C2 --> C22["C2.2 Vitrages"]
    C2 --> C23["C2.3 Cadre"]
    C2 --> C24["C2.4 Joints d'étanchéité"]
    C2 --> C25["C2.5 Joint central"]
    C3 --> C31["C3.1 Verrous mécaniques"]
    C3 --> C32["C3.2 Isolation (carré de Berne)"]
    C3 --> C33["C3.3 Commande de secours intérieure"]
    C3 --> C34["C3.4 Commande de secours extérieure"]
    C4 --> C41["C4.1 Calculateur de porte (DCU)"]
    C4 --> C42["C4.2 Bouton d'ouverture"]
    C4 --> C43["C4.3 Voyant et buzzer"]
    C5 --> C51["C5.1 Détection d'obstacle"]
    C5 --> C52["C5.2 Capteur de fin de course"]
    C5 --> C53["C5.3 Capteur de verrouillage"]
    C7 --> C71["C7.1 Alimentation"]
    C7 --> C72["C7.2 Câblage"]
    C7 --> C73["C7.3 Connectique"]
```

| Sous-ensemble | À quoi ça sert |
|---|---|
| **C1 Mécanisme** | Le « muscle » : un moteur entraîne une vis qui fait bouger les vantaux. |
| **C2 Vantaux et étanchéité** | La porte elle-même : panneaux, vitres, cadre, joints contre l'eau, l'air et le bruit. |
| **C3 Verrouillage** | Le « cadenas » : garde la porte fermée en marche. Contient aussi les commandes de secours et la clé qui permet de condamner une porte en panne (carré de Berne). |
| **C4 Contrôle** | Le « cerveau » : le DCU reçoit les ordres du conducteur, pilote le moteur, gère le bouton voyageur, le voyant et le buzzer. |
| **C5 Capteurs** | Les « yeux » : voient si un voyageur est coincé, si la porte est au bout de sa course, si elle est bien verrouillée. |
| **C6 Marchepied** | Comble l'espace entre le quai et le train. |
| **C7 Transverses** | Les « nerfs » et les « vaisseaux » : alimentation, câbles, connecteurs. |

### 3.2 Comment j'ai trouvé les modes de défaillance

Un mode de défaillance découle toujours **d'une fonction** que la porte doit assurer.

```mermaid
flowchart TD
    A["1. Délimiter le périmètre"]
    B["2. Lister l'environnement<br/>Avec qui ou quoi la porte interagit-elle ?"]
    C["3. Écrire les fonctions<br/>Que doit faire la porte pour chacun ?"]
    D["4. Décomposer la porte<br/>7 sous-ensembles, 22 composants"]
    E["5. Croiser fonctions et composants"]
    F["6. Pour chaque croisement :<br/>comment ce composant peut-il faire échouer cette fonction ?"]
    G["Mode → cause → effet → détection"]
    A --> B --> C --> E
    A --> D --> E
    E --> F --> G
```

**Étapes 1 et 2 : le périmètre et l'environnement.** Voyageur, quai, conducteur, agent de bord, pompiers, TCMS, alimentation électrique et pneumatique, environnement (pluie, gel, feu), caisse, agent de maintenance.

**Étape 3 : les fonctions (diagramme pieuvre).** Pour chaque élément de l'environnement, je me suis demandé ce que la porte doit faire vis-à-vis de lui.

![Diagramme pieuvre](images/diagramme_pieuvre.png)

Règle de contrôle : chaque élément de l'environnement doit être relié à au moins une fonction. C'est cette règle qui m'a fait ajouter **FC13** « S'adapter à l'énergie fournie par le train ». J'ai sorti **FC8** « Être maintenable » de l'AMDEC : c'est une vraie exigence, mais elle relève de l'analyse de maintenabilité.

**Étapes 4 et 5 : la matrice fonctions × composants.** Chaque case cochée devient au moins une ligne de l'AMDEC, ce qui garantit qu'aucun couple n'est oublié.

**Étape 6 : trouver le mode.** Pour chaque case cochée, je passe en revue des familles de défaillance classiques :

| Famille | Question | Exemple sur le verrou (rester verrouillé en marche) |
|---|---|---|
| Perte de fonction | Il ne le fait pas du tout ? | Ne se verrouille pas |
| Fonction intempestive | Il le fait quand il ne faut pas ? | Se déverrouille tout seul en marche |
| Fonction dégradée | Il le fait mal ou à moitié ? | Pêne mal engagé |
| Fonction tardive | Il le fait trop tard ? | Déverrouillage tardif à quai |
| Fonction intermittente | Il le fait par à-coups ? | (pour un capteur) Signal qui clignote |

**Les 4 règles que je me suis imposées**

1. **Une ligne = un composant.** Si la cause est « panne du DCU », la ligne appartient au DCU, pas au verrou.
2. **Causes internes uniquement.** Les pannes des autres pièces sont traitées dans leurs propres lignes.
3. **Mode et effet cohérents.** L'effet doit découler logiquement du mode.
4. **Détection = un moyen** (capteur, alarme, contrôle en maintenance), jamais une autre panne.

**Un piège évité : la panne cachée.** Un capteur de verrouillage peut tomber en panne de deux façons opposées :

- il dit « **pas verrouillé** » alors que la porte l'est : le train refuse de partir. Gênant, mais **sûr** ;
- il dit « **verrouillé** » alors que la porte ne l'est pas : le train part avec une porte ouverte. **C'est l'événement redouté principal**, et rien ne le signale.

Ces deux cas sont deux lignes distinctes : ils n'ont ni la même gravité ni les mêmes remèdes.

### 3.3 Comment j'ai classé les risques

Chaque mode reçoit trois notes de 1 à 4 :

| Note | **G** Gravité | **O** Occurrence | **D** Détection (*chance de ne PAS voir la panne à temps*) |
|---|---|---|---|
| 4 | Mort ou blessure grave possible | Plusieurs fois par mois sur la flotte | Panne cachée, rien ne la signale |
| 3 | Blessure légère, train immobilisé | Plusieurs fois par an | Visible seulement en maintenance |
| 2 | Retard, porte condamnée | Quelques fois sur la vie de la flotte | Alarme ou diagnostic probable |
| 1 | Simple gêne | Jamais attendue | Détection automatique qui met le train en sécurité |

**Criticité C = G × O × D** (de 1 à 64).

- C ≥ 16 : action obligatoire (fiabiliser la pièce ou ajouter une détection) ;
- **G = 4 : action obligatoire quelle que soit la criticité.** Une panne qui peut tuer reste prioritaire même si elle est rare ;
- 8 ≤ C < 16 : à surveiller ;
- C < 8 : acceptable.

### 3.4 Points les plus critiques

| Composant | Mode de défaillance | G | O | D | C |
|---|---|---|---|---|---|
| Détection d'obstacle | Ne détecte pas un voyageur ou un objet coincé | 4 | 2 | 4 | **32** |
| Verrou | Verrouillage partiel (pêne mal engagé) | 4 | 2 | 3 | **24** |
| Détection d'obstacle | Ne signale pas un objet fin coincé | 4 | 2 | 3 | **24** |
| Commande de secours extérieure | Les pompiers ne peuvent pas ouvrir de l'extérieur | 3 | 2 | 4 | **24** |
| Capteur de verrouillage | Indique « verrouillé » à tort (panne cachée) | 4 | 1 | 4 | **16** |

---

## 4. Confrontation aux données de pannes (REX)

> **En bref**
> - **Méthode :** rapprochement des 334 pannes 2023-2025 avec les lignes de l'AMDEC, recalage des notes d'occurrence, Pareto, contrôle de la qualité des données.
> - **Résultat clé :** 3 types de pannes font 45 % du total (capteur de fin de course, moteur, réducteur) ; 6 modes réellement observés manquaient à l'AMDEC.
> - **Ce que j'en conclus :** le REX corrige l'AMDEC « à dire d'expert », mais ses données doivent être critiquées avant usage : 28 moteurs ont été remplacés pour rien.

Ce que j'ai fait :

- **Relié chaque panne à une ligne de l'AMDEC**, et ajouté 6 lignes pour des modes observés que je n'avais pas prévus.
- **Recalé les notes d'occurrence** : ≥ 12 pannes par an sur la flotte → O = 4 ; ≥ 2 par an → O = 3 ; sinon O = 2.
- **Fait un Pareto** : le capteur de fin de course encrassé ou déréglé est la première cause (68 pannes, 859 minutes de retard).
- **Contrôlé la qualité des données** :

| Problème trouvé | Conséquence |
|---|---|
| La colonne « Composant » indique où la panne *se voit*, pas d'où elle *vient* | 28 « pannes moteur » étaient des défauts d'alimentation, 30 « pannes capteur » des câbles abîmés. Il a fallu les reclasser. |
| Remplacements inutiles | Le moteur a été changé 28 fois pour un problème d'alimentation (≈ 15 000 €). Gain direct possible. |
| Champs vides ou incohérents | Une panne sans composant ni cause, des durées et coûts manquants, des commentaires générés automatiquement et faux. |
| Pas d'heures de fonctionnement | Les dates seules ne suffisent pas pour un Weibull : il faut des durées de vie (voir section 5). |

---

## 5. Weibull et Kaplan-Meier : comment les pièces vieillissent

> **En bref**
> - **Méthode :** reconstitution des durées de vie de chaque pièce (de la pose à la panne ou au 31/12/2025), en cycles d'ouverture ; loi de Weibull estimée par régression (rangs de Johnson, rang médian de Bernard) et par maximum de vraisemblance ; Kaplan-Meier pour vérifier sans supposer de loi.
> - **Résultat clé :** le moteur vieillit (β ≈ 2,3 à 2,9), le capteur de fin de course tombe en panne presque au hasard (β ≈ 1,1 à 1,3).
> - **Ce que j'en conclus :** remplacer le moteur à âge fixe peut se justifier ; pour le capteur, un remplacement préventif ne sert à rien, il faut le nettoyer et le régler.

### 5.1 Les données

Le REX ne donne que des dates. J'ai donc construit une table de **durées de vie** : une ligne par pièce, de sa pose à sa dépose ou à la fin d'observation. Les pannes 2023-2025 sont celles du REX ; l'historique 2015-2022 est fictif. Les jours sont convertis en **cycles d'ouverture** avec le nombre moyen de cycles par jour de chaque rame.

Une pièce encore en service, ou déposée pour une autre raison, est une **censure** : on sait seulement qu'elle a vécu *au moins* cette durée. Ces lignes doivent rester dans l'analyse, sinon on sous-estime la durée de vie. Pour le moteur, 528 pièces sur 590 sont censurées.

### 5.2 Résultats

| Composant | Pannes / pièces | β régression | η régression (cycles) | β vraisemblance | η vraisemblance (cycles) | Lecture |
|---|---|---|---|---|---|---|
| Moteur | 62 / 590 | 2,88 | 51 067 | 2,32 | 64 833 | β > 1 : usure, le risque augmente avec l'âge |
| Capteur de fin de course | 36 / 528 | 1,14 | 261 596 | 1,31 | 192 683 | β proche de 1 : pannes plutôt aléatoires |
| Verrou | 3 / 483 | 3,22 | 120 599 | 3,04 | 152 256 | 3 pannes seulement : estimation très incertaine |

Comme les données sont simulées, je connais les vraies valeurs qui ont servi à les générer (moteur : β = 2,8 ; η = 65 000). Cela m'a permis de mesurer l'erreur de chaque méthode.

### 5.3 Kaplan-Meier : quelle estimation croire ?

Kaplan-Meier estime la survie directement à partir des données, sans supposer de loi. Pour le moteur, à 36 770 cycles (dernière panne observée) :

| Méthode | Survie estimée |
|---|---|
| Kaplan-Meier (données) | 0,77 |
| Weibull par vraisemblance | 0,76 |
| Weibull par régression | 0,68 |

**La vraisemblance colle aux données ; la régression est trop pessimiste.** C'est attendu avec 90 % de censures : la régression ne s'appuie que sur les 62 pannes. Je retiens donc l'estimation par vraisemblance pour la suite. Je n'ai pas fait de Kaplan-Meier pour le verrou : avec 3 pannes, la courbe n'apporte rien.

---

## 6. Arbre de défaillance : le risque d'ouverture en marche

> **En bref**
> - **Méthode :** arbre de défaillance de l'événement redouté « ouverture d'une porte en marche », quantifié avec les taux de défaillance du REX et des valeurs fictives ; probabilité moyenne des pannes cachées = λ × T / 2 (T = intervalle de test).
> - **Résultat clé :** 1,24 × 10⁻⁷ par heure et par porte, soit environ **120 fois l'objectif** de 10⁻⁹.
> - **Ce que j'en conclus :** un court-circuit peut à lui seul ouvrir la porte en marche. Ce **point de défaillance unique** représente 81 % du risque : il faut le supprimer par la conception.

### 6.1 L'arbre

![Arbre de défaillance](images/arbre_defaillance.png)

La porte s'ouvre en marche par deux chemins (porte OU) :

- **EB1 : déverrouillage commandé à tort.** Soit un court-circuit alimente le déverrouillage (E6), soit le DCU commande à tort (E4) ET le blocage d'ouverture au-dessus de 5 km/h est défaillant (E5).
- **EB2 : ouverture par défaut de maintien.** Un effort s'exerce sur la porte (E7 : appui d'un voyageur, onde de pression en tunnel) ET la porte n'est plus tenue par le verrou : ressort cassé (E1), ou pêne usé (E2) ET capteur qui indique « verrouillé » à tort (E3).

### 6.2 Les données d'entrée

| Événement | Description | Type | Q (probabilité retenue) |
|---|---|---|---|
| E1 | Ressort du verrou cassé | Révélée | 2,0 × 10⁻⁷ |
| E2 | Pêne usé, verrouillage partiel | Cachée, T = 876 h | 1,7 × 10⁻⁴ |
| E3 | Capteur de verrouillage « verrouillé » à tort | Cachée, T = 876 h | 2,2 × 10⁻⁴ |
| E4 | DCU commande le déverrouillage en marche | Révélée | 1,0 × 10⁻⁶ |
| E5 | Blocage à 5 km/h défaillant | Cachée, T = 876 h | 8,8 × 10⁻⁵ |
| E6 | Court-circuit qui alimente le déverrouillage | Révélée | 1,0 × 10⁻⁷ |
| E7 | Effort sur la porte en marche | Condition | 0,1 |

Hypothèses : pour une défaillance révélée, Q = λ × 1 h de mission ; pour une défaillance cachée, Q = λ × T / 2, avec T = 876 h (test à chaque visite préventive de 2 mois, comme dans la RCM). Le taux du pêne usé vient du REX ; les autres valeurs sont fictives.

### 6.3 Résultat et coupes minimales

Une **coupe minimale** est le plus petit ensemble d'événements qui, ensemble, provoquent l'événement redouté.

| Coupe minimale | Ordre | Probabilité | Part du risque |
|---|---|---|---|
| {E6} court-circuit | **1** | 1,0 × 10⁻⁷ | **81 %** |
| {E7, E1} effort + ressort cassé | 2 | 2,0 × 10⁻⁸ | 16 % |
| {E7, E2, E3} effort + pêne usé + capteur à tort | 3 | 3,8 × 10⁻⁹ | 3 % |
| {E4, E5} DCU à tort + blocage défaillant | 2 | 8,8 × 10⁻¹¹ | < 0,1 % |
| **Événement redouté ER1** | | **1,24 × 10⁻⁷ /h** | 100 % |

### 6.4 Ce que ça m'apprend

- **Un point de défaillance unique domine.** Une coupe d'ordre 1 sur un événement catastrophique est inacceptable en ferroviaire. Le déverrouillage devrait exiger deux conditions indépendantes, par exemple l'alimentation du déverrouillage câblée en série avec le contact de vitesse nulle. E6 passerait alors à l'ordre 2.
- **Supprimer E6 ne suffit pas.** Le risque tomberait à environ 2,4 × 10⁻⁸, encore 24 fois au-dessus de l'objectif. Il faut aussi agir sur la branche du verrou : deux points de verrouillage indépendants (section 7.2) et des tests plus fréquents des pannes cachées (section 8).
- **La redondance du DCU fonctionne :** la branche {E4, E5} est négligeable parce que deux défaillances sont nécessaires.

---

## 7. Diagrammes de fiabilité : où agir en premier

> **En bref**
> - **Méthode :** diagramme série pour la fonction « s'ouvrir et se fermer à quai » ; diagramme parallèle (1 sur 2) pour « rester verrouillée en marche », avec une part de défaillances de cause commune (DCC).
> - **Résultat clé :** le capteur de fin de course pèse 29 % du taux de défaillance de la chaîne ; une cause commune de 5 % rend la redondance du verrou 20 fois moins efficace.
> - **Ce que j'en conclus :** la première action d'exploitation porte sur le capteur de fin de course ; une redondance ne vaut que si ses deux voies sont réellement indépendantes.

### 7.1 Série : s'ouvrir et se fermer à quai

Huit blocs en série, avec les taux de défaillance du REX :

| Bloc | Pannes en 3 ans | Part du λ total | Rang |
|---|---|---|---|
| Capteur de fin de course | 79 | 29,5 % | 1 |
| Moteur | 42 | 15,7 % | 2 |
| Réducteur | 41 | 15,3 % | 3 |
| Faisceau | 30 | 11,2 % | 4 |
| Alimentation | 28 | 10,4 % | 5 |
| Guidage | 19 | 7,1 % | 6 |
| DCU (hors pannes du réseau train) | 18 | 6,7 % | 7 |
| Connectique | 11 | 4,1 % | 8 |

- λ de la chaîne : 3,54 × 10⁻⁵ par heure, soit un **MTBF d'environ 28 000 heures** par porte.
- Sur une journée de service (14,4 h) : R = 0,9995 pour une porte, R = 0,992 pour les 16 portes d'une rame.
- **Diviser par deux les pannes du capteur de fin de course réduit d'environ 15 % le taux de défaillance de la porte.**

Les joints (porte gelée), le bouton voyageur, le bord sensible et le marchepied ne sont pas dans ce diagramme : ils ne participent pas directement au mouvement de la porte.

### 7.2 Parallèle : rester verrouillée en marche

Deux points de verrouillage, un seul suffit (1 sur 2), λ = 5 × 10⁻⁷ par heure, sur un an sans contrôle :

| Hypothèse | Probabilité de perdre la fonction |
|---|---|
| Pannes indépendantes | 6,9 × 10⁻⁶ |
| 5 % de défaillances de cause commune | 1,4 × 10⁻⁴ |

La cause commune (même lot de pièces, même usure, même erreur de maintenance) multiplie le risque par **20**.

---

## 8. RCM : le plan de maintenance

> **En bref**
> - **Méthode :** pour chaque mode, logique de décision RCM : la panne se voit-elle ? Touche-t-elle la sécurité ? Gêne-t-elle l'exploitation ? Puis choix de la tâche qui est à la fois faisable et rentable.
> - **Résultat clé :** 6 modes traités à ce jour, dont les plus coûteux et deux défaillances cachées de sécurité.
> - **Ce que j'en conclus :** le test du bord sensible doit passer de 2 mois à 35 jours de service ; le capteur de fin de course se nettoie, il ne se remplace pas.

### 8.1 Les décisions

| Mode | Famille | Tâche | Intervalle | Pourquoi |
|---|---|---|---|---|
| Verrou : pêne mal engagé (C3.1-FC1-3) | Cachée, sécurité | Conditionnelle : contrôle de l'usure du pêne | 2 mois | L'usure progresse et se mesure. Avec un délai P-F de 6 mois (hypothèse), on a 3 occasions de la voir ; le risque de la manquer est de 0,1 %. |
| Bord sensible : ne détecte pas un obstacle (C5.1-FC3-1) | Cachée, sécurité | Test périodique (recherche de panne) | **35 jours de service** | Pas de signe avant-coureur. Une visite tous les 2 mois donne une indisponibilité U = 1,7 × 10⁻⁴, au-dessus de l'objectif de 10⁻⁴. |
| Capteur de fin de course : pas de signal « fermée » (C5.2-FC4-2) | Opérationnelle | Restauration : nettoyage et réglage | 2 mois | Première cause de panne (68 en 3 ans). Le capteur est encrassé ou déréglé, pas usé (β proche de 1). |
| Moteur : ne tourne pas (C1.1-FP1-1) | Opérationnelle | Remplacement systématique | voir 8.2 | β > 1 : usure. |
| Transmission : grippage (C1.2-FC2-1) | Opérationnelle | Restauration : graissage | 2 mois | 41 pannes en 3 ans, surtout par manque de lubrification ; le graissage a suffi 21 fois sur 41. |
| Actionneur : ne maintient plus la porte plaquée (C1.1-FC1-1) | Cachée, sécurité | *À compléter* | | |

### 8.2 À quel âge remplacer le moteur ?

L'âge optimal minimise le coût par cycle (remplacement prévu : 514 € ; panne : 1 449 €, retard compris). Il dépend fortement de l'estimation de Weibull retenue :

| Estimation | Âge optimal | Gain par rapport au correctif seul |
|---|---|---|
| Régression (β = 2,88 ; η = 51 067) | 33 700 cycles (environ 11 ans) | 24 % |
| **Vraisemblance** (β = 2,32 ; η = 64 833) | **45 700 cycles (environ 15 ans)** | **16 %** |

Je retiens la vraisemblance, plus fidèle aux données (section 5.3). L'âge obtenu dépasse toutefois la plus longue durée observée (≈ 44 000 cycles) : c'est une extrapolation, à confirmer avec le REX des prochaines années.

### 8.3 La visite préventive est-elle rentable ?

Par porte et par an : une visite tous les 2 mois coûte 117 € ; les pannes actuelles coûtent 336 € (1 450 € par panne, retard compris). **La visite est rentable dès que, sans elle, les pannes augmenteraient d'au moins 35 %.**

---

## 9. Conclusions

1. **Le risque de sécurité est dominé par la conception, pas par la maintenance.** Le court-circuit qui alimente le déverrouillage est un point de défaillance unique (81 % du risque d'ouverture en marche). C'est la première recommandation.
2. **Les défaillances cachées sont le vrai danger.** Elles n'apparaissent pas dans le REX : zéro panne enregistrée ne prouve pas qu'elles n'arrivent jamais. Elles se gèrent par des tests périodiques calculés, pas par l'historique.
3. **Le coût d'exploitation est dominé par trois postes :** capteur de fin de course, moteur et réducteur. Nettoyer et régler le capteur, graisser le réducteur et diagnostiquer l'alimentation avant de changer un moteur sont des gains rapides.
4. **Les données doivent être critiquées avant d'être utilisées.** Sans reclassement, le moteur aurait été jugé bien moins fiable qu'il ne l'est.
5. **La méthode d'estimation change la décision.** Sur des données très censurées, la régression de Weibull peut avancer un remplacement de plusieurs années ; Kaplan-Meier permet de trancher.

---

## 10. Limites et suite du projet

**Limites**

- Toutes les données sont fictives ; une partie des taux de l'arbre de défaillance l'est aussi.
- L'objectif de 10⁻⁹ par heure est fixé pour l'exercice.
- Les durées de vie sont converties en cycles avec une moyenne par rame, identique pour toutes ses portes.
- Une seule défaillance par panne (pas de défaillances combinées dans le REX).

**Suite**

- Compléter la RCM sur les 60 modes qui demandent une action.
- ✅ Étude de Weibull en Python (notebook 01, bibliothèques `reliability` et `lifelines`) : elle retrouve les résultats Excel et ajoute les intervalles de confiance.
- Maintenance prédictive : comparer 3 modèles de survie (Weibull AFT, Cox, forêt aléatoire de survie) — en cours.
- Construire un tableau de bord Power BI de suivi du REX.

---

## 11. Compétences mobilisées

- **Analyse fonctionnelle** : périmètre, milieu extérieur, diagramme pieuvre, fonctions principales et contraintes
- **AMDEC** selon IEC 60812 : modes, causes, effets, détection, grille de cotation, seuils de décision
- **Analyse de données de REX** : rapprochement avec l'AMDEC, Pareto, critique de la qualité des données
- **Statistiques de fiabilité** : loi de Weibull (régression et vraisemblance), censures, Kaplan-Meier
- **Analyse de sécurité** : arbre de défaillance, coupes minimales, défaillances cachées, intervalles de test
- **Diagrammes de fiabilité** : série, k sur n, défaillances de cause commune
- **RCM** : logique de décision, tâches conditionnelles et systématiques, âge optimal de remplacement, rentabilité
- **Culture ferroviaire** : boucle portes fermées, EN 50126, EN 14752

---

## 12. Fichiers

| Fichier | Contenu |
|---|---|
| `00_cadrage.md` | Note de cadrage : objectif, référentiel, périmètre, hypothèses |
| `AMDEC_porte_REX_2023-2025.xlsx` | Analyse fonctionnelle, AMDEC, grille de cotation, REX et synthèse, durées de vie, paramètres, arbre de défaillance |
| `Etude_Weibull_Kaplan-Meier.xlsx` | Weibull (régression et vraisemblance) et Kaplan-Meier du moteur, du capteur de fin de course et du verrou |
| `Etude_RBD_RCM_porte.xlsx` | Diagrammes de fiabilité série et parallèle, RCM, intervalle de test, âge de remplacement, rentabilité |
| `data-science/data/` | Données d'entrée de l'étude Python (CSV) : durées de vie, parc, REX, paramètres, résultats Excel de référence |
| `data-science/notebooks/01_weibull_kaplan_meier.ipynb` | Weibull et Kaplan-Meier en Python, intervalles de confiance, âge optimal de remplacement |
| `data-science/requirements.txt` | Versions des bibliothèques Python utilisées |
| `images/schema_porte.svg` / `.png` | Schéma de la porte |
| `images/diagramme_pieuvre.png` | Analyse fonctionnelle externe |
| `images/arbre_defaillance.png` | Arbre de défaillance |

*Toutes les données de ce dépôt sont fictives et créées pour l'apprentissage.*
