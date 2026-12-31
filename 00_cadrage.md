# AMDEC des portes voyageurs – Note de cadrage

## Objectif
Identifier les modes de défaillance des portes d'accès voyageurs, leurs causes et leurs effets
sur l'exploitation et la sécurité, puis les hiérarchiser par leur criticité afin de prioriser
les actions de maintenance et d'amélioration.

## Référentiel
- Cadre RAMS : EN 50126-1 et EN 50126-2 (édition 2017)
- Méthode : IEC 60812
- Phase du cycle de vie : phase 11, exploitation, maintenance et suivi des performances.
  L'AMDEC, établie en conception, est ici mise à jour à partir du retour d'expérience
  (3 ans de pannes réelles), ce qui permet de fonder les cotations sur des données observées
  plutôt que sur des estimations.

## Périmètre
- Système étudié : porte d'accès voyageurs (16 par rame, 30 rames).
- Inclus : capteur de fin de course, motoréducteur, calculateur de porte (DCU), guidage,
  joints d'étanchéité, bouton voyageur, marche mobile, bord sensible, verrouillage.
- Exclus : portes de cabine de conduite, intercirculations, commande des portes depuis la cabine.
- Niveau d'analyse : composant.
- Données d'entrée : onglet « pannes_portes_2023_2025 » (334 pannes correctives, 2023-2025)
  et onglet « Parc » (mise en service et sollicitation des 30 rames), dans AMDEC_porte_REX_2023-2025.xlsx.

## Définitions retenues
- Défaillance : perte de l'aptitude d'un élément à accomplir une fonction requise.
- Mode de défaillance : manière dont la défaillance se manifeste.
- Gravité : importance des conséquences de la défaillance sur la sécurité et le service
  (4 niveaux, voir l'onglet « Grille de cotation »).
- Occurrence : fréquence d'apparition d'un mode, exprimée en pannes par an sur la flotte
  (4 niveaux, voir l'onglet « Grille de cotation »).
- Détection : capacité à détecter la défaillance avant qu'elle produise son effet ;
  la cotation augmente quand la détection devient plus difficile.

## Hypothèses et limites
- Données synthétiques, générées pour l'exercice.
- Seules les pannes correctives sont analysées ; les défauts trouvés en visite préventive
  sans panne ne sont pas recensés.
- La cotation de détection est déduite du mode de détection observé (diagnostic embarqué,
  conducteur, voyageur, visite préventive).
- L'exposition est estimée à partir d'un nombre moyen de cycles par porte et par jour,
  identique pour toutes les portes d'une même rame.
- Chaque panne est rattachée à un seul mode de défaillance (pas de défaillances combinées).
- Verrou « à manque d'énergie » : il reste fermé quand l'alimentation est coupée.

## Livrables attendus
- Tableau AMDEC (modes, causes, effets, cotations, criticité).
- Plan d'actions pour les modes les plus critiques, avec la criticité attendue après action.
- Confrontation au REX : rapprochement des pannes avec l'AMDEC, recalage des occurrences,
  Pareto des modes les plus récurrents, critique de la qualité des données.
