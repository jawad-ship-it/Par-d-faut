# Radar PAF — outil de prospection PAF Atelier

Source de l'Artifact « Radar PAF » :
https://claude.ai/code/artifact/83d9e5b9-5eb6-4886-b877-c48ab8284e16

## Fichiers

- `index.html` — la page complète (contenu auteur : pas de `<!doctype>`, `<html>`,
  `<head>` ni `<body>`, la plateforme les ajoute à la publication).
- `data/state.json` — **non versionné ici** : ce fichier vit dans l'artifact publié.
  Il est créé et mis à jour par la page elle-même via la forme *files* de
  `publish()`. C'est la source de vérité des données métier.

## Persistance

Le bloc `<script id="paf-state">` d'`index.html` est une **graine d'amorçage**,
plus la source de vérité. Au démarrage :

1. rendu immédiat depuis la graine ;
2. `fetch('data/state.json')` :
   - 404 (ou HTML renvoyé sur un chemin inconnu) → première exécution, la graine
     est conservée, le premier enregistrement crée le fichier ;
   - JSON valide → source de vérité, remplace la graine ;
   - erreur réseau / 5xx / JSON illisible → **écriture désactivée**, pour ne
     jamais écraser des données plus récentes.
3. Arbitrage : le fichier prime, sauf si la graine porte un `version`
   strictement supérieur (cas d'une republication du HTML hors de la page).

L'enregistrement passe par `artifact.publish({'data/state.json': json})`.
Cette forme ne recharge pas la vue émettrice : vue, filtres et sélection
survivent.

⚠️ Republier `index.html` depuis l'outil Artifact ne met pas à jour
`data/state.json` — la graine devient alors périmée, mais elle n'est jamais
préférée au fichier (sauf `version` supérieur, cf. point 3).

⚠️ Les Routines de prospection écrivent encore la graine dans le HTML : elles
doivent être migrées vers `data/state.json` avant de relancer une prospection
depuis la page.
