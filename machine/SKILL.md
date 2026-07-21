---
name: design-system-md
description: À utiliser avant de créer ou modifier de l'UI ou un parcours documenté, ou d'auditer un écran ou un parcours existant (formulaire, création de compte, dashboard/collection, page de contenu, notification/alerte, ou retouche d'un composant, d'une fondation, d'un langage ou d'un principe). Charge le contexte minimal du Design System MD via son routeur, applique ses règles UX/UI et ses tokens (build) ou les confronte à l'interface auditée (audit), et remonte les cas non couverts au lieu d'improviser.
---

# Design System MD — compétence de consommation

> Généré par `tools/genere-routeur.js` — ne pas éditer à la main.
> Cette compétence **n'ajoute aucune règle** : elle branche l'agent sur la distribution
> déjà présente dans ce dossier. Le routeur (`AGENTS.md`/`CLAUDE.md`), les `RULES-*.md`
> et `tokens.yaml` font foi.

## Quand l'utiliser

- **Formulaire** — login / connexion, contact, checkout, réglages — toute page dont le cœur est une saisie isolée.
- **Collection** — dashboard, liste, grille de cartes, galerie, résultats de recherche.
- **Page de contenu** — article, landing, page marketing, documentation, à-propos.
- **Feedback** — notification, message d'état, bannière, confirmation, erreur globale.
- **Création de compte** — inscription, sign-up, « créer un compte », écran d'enregistrement.
- Toute **retouche** d'un composant (bouton, champ, carte, alerte), d'un pattern, d'un flow,
  d'une fondation (couleurs, espacements, rayons, typographie), d'un langage (interaction, mouvement, émotion, voix)
  ou d'un principe (accessibilité, adaptation).
- Tout **audit** d'un écran ou d'un parcours existant — le vôtre ou une interface tierce : confrontation
  aux règles via le § « Mode audit » du routeur, sans jamais improviser de critère.

## Protocole de lecture

1. Charge d'abord **`AGENTS.md`** (ou `CLAUDE.md`, contenu identique) : c'est le routeur.
2. Applique son protocole — identifie l'intention, charge **uniquement** le bundle
   correspondant, résous les `requires`, n'ajoute une extension que si son contexte se
   présente réellement dans la demande.
3. Toute valeur visuelle vient de **`tokens.yaml`** — jamais de valeur codée en dur.
4. Ne lis **pas** la couche `atelier/` (sujets, inventaires et noyau source)
   pendant un build : ce paquet en est la compilation à jour.

## Mode audit

Pour « audite cet écran / ce parcours » : suis le § « Mode audit » du routeur — bundle de
l'intention **sans** `tokens.yaml` (les tokens sont l'implémentation de référence, jamais un
critère d'audit), confrontation qui **cite ses règles**, statut de frontière appliqué (une
*divergence de registre* n'est pas un défaut), constats « non couverts » remontés tels quels.

## Quand une règle manque

- Sujet hors périmètre (modale, table, navigation, datepicker…) : **stoppe et remonte**, n'improvise pas à partir des règles voisines.
- Décision de design non tranchée (style/tone, niveau de friction, wording, cas absent) :
  **stoppe, expose les options, attends l'arbitrage**. Les lignes `CONFIANCE` des RULES
  calibrent la vitesse de remontée (établi > convergence > cas isolé > non formalisé).

## Structure du paquet

Dossier plat : `AGENTS.md` + `CLAUDE.md` (le routeur — un seul est chargé selon l'agent),
`tokens.yaml`, les `RULES-<sujet>.md` de base et leurs extensions contextuelles `form-*` et `creation-compte-*`, et ce `SKILL.md`.
Seule modification autorisée côté consommateur : les **valeurs** de `tokens.yaml`, jamais ses noms.

## Version

Alignée sur la release de la distribution. Régénéré à chaque build (`node tools/build.js`).

## Test d'installation

Demande « **Crée une page de login.** » La compétence est bien branchée si l'agent :
charge le seul bundle **Formulaire** ; utilise les valeurs de `tokens.yaml` ; ne crée
aucune couleur ou valeur visuelle arbitraire ; remonte les arbitrages non couverts au lieu
de les prendre silencieusement.

Demande « **Audite cette page de login.** » Le mode audit est bien branché si l'agent :
charge le bundle Formulaire **sans** `tokens.yaml` ; cite la règle fondant chaque constat ;
distingue non-conformité (propriété universelle) / divergence de registre (parti pris) /
non couvert ; ne juge jamais l'interface contre les tokens du système.
