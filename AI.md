# Natural Slop · 2026-12-27

[Overview / Présentation](README.md) · [Source JSON](statistiques.json) · [EN](index.html) · [FR](index.html#fr)

## English

Unofficial FPS/RTS design for Source 1. Combine, Resistance and Xen each target 33 players including a commander. The 99-player format and 120 FPS remain unverified. No playable build is distributed here.

Read the UTF-8 JSON directly. Keep French keys and IDs unchanged when translating.

- `profils` contains [category, count] pairs totaling 193 design profiles including shared profiles and wildlife.
- `regles` contains [status, count] pairs totaling 362. Retenu = adopted, Provisoire = provisional, Essai = trial, Historique = historical, Référence = reference. The 134 adopted rules describe decisions. Implementation status is unknown.
- `recherche` lists 18 proposals. `id` prefixes C, R and X identify the respective factions above. `nom` is the French name. `pre` is the prerequisite ID or the string `"0"` for a starting node. X5 and X6 are exploratory.
- `controles` covers document checks only. Across `n` = 16 local comparisons, the targeted set (`executes` = 24 of 64 checks) found the same 12 alerts. Full and targeted totals (`pleinMs`, `cibleMs`) and medians (`medianePleine`, `medianeCible`) use milliseconds. `gain` = 100 × (1 − cibleMs / pleinMs) ≈ 60.68%. No server or frame-rate inference follows.

## Français

Projet FPS/STR non officiel sur Source 1. Le Combine, la Résistance et Xen visent chacun 33 joueurs, commandant compris. Les 99 joueurs et les 120 images/s restent à vérifier. Aucune version jouable distribuée ici.

Lisez le JSON UTF-8 directement. Conservez les clés françaises et les identifiants lors de la traduction.

- `profils` contient des couples [catégorie, nombre] pour 193 profils de conception, faune et profils communs compris.
- `regles` contient des couples [statut, nombre] pour 362 règles. Les 134 règles retenues décrivent des décisions. Leur état d’implémentation est inconnu.
- `recherche` recense 18 propositions. Les préfixes C, R et X de `id` suivent l’ordre des factions ci-dessus. `nom` désigne le libellé français. `pre` indique l’identifiant requis ou la chaîne `"0"` au départ. X5 et X6 restent exploratoires.
- `controles` concerne uniquement les documents. Sur `n` = 16 comparaisons locales, la sélection (`executes` = 24 contrôles sur 64) a retrouvé les mêmes 12 alertes. Cumuls complets et ciblés (`pleinMs`, `cibleMs`) et médianes (`medianePleine`, `medianeCible`) sont en millisecondes. `gain` = 100 × (1 − cibleMs / pleinMs) ≈ 60,68 %. Aucun résultat sur le serveur ou les images/s ne peut en être déduit.

## Production · 8 weeks / 8 semaines

[English charts](https://t-h-i-b-a-u-l-t.github.io/NaturalSlop/#en-production) · [Graphiques en français](https://t-h-i-b-a-u-l-t.github.io/NaturalSlop/#fr-production)

In `statistiques.json`, `production.semaines` covers seven previous calendar weeks and the current week through `dateUTC`. Counts include tooling and GameSKILL. Null means missing records. Reviews are individual opinions, not releases.

Dans `statistiques.json`, `production.semaines` inclut les sept semaines précédentes et la semaine en cours jusqu’à `dateUTC`. Le registre inclut les outils et GameSKILL. Null indique une absence de données. Chaque avis correspond à une évaluation individuelle. Les groupes design, tools, docs, process et other répartissent les missions par type.

### Estimated hours / Heures estimées

`production.travail` reports cumulative and eight-week totals in minutes. Sort unique prompt timestamps across project threads and add only consecutive gaps of at most 30 minutes. Split at UTC midnight before rounding each aggregate separately. Short waits may count. A prompt without a neighbour within 30 minutes on either side adds 20 minutes to its UTC date. This is an estimate of conversational activity, not payroll time. Earlier weeks have no review data before 2026-12-21.

Les durées cumulées et sur huit semaines sont en minutes. Les horodatages des prompts du projet sont fusionnés et dédoublonnés. Seuls les intervalles consécutifs de 30 minutes au plus sont additionnés, répartis à minuit UTC puis arrondis séparément. Les attentes courtes peuvent compter. Un prompt sans voisin dans les 30 minutes avant ou après ajoute 20 minutes à sa date UTC. Les revues ne sont documentées qu’à partir du 21 décembre 2026. Les horodatages individuels restent privés.

The publication field describes a documentation snapshot. Blender verification does not establish engine compatibility. / Le champ publication décrit la vitrine. Le test Blender ne valide pas l’intégration moteur.
