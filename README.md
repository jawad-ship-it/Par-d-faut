# Radar PAF — outil de prospection PAF Atelier

Source de l'Artifact « Radar PAF » :
https://claude.ai/code/artifact/83d9e5b9-5eb6-4886-b877-c48ab8284e16

`index.html` est le contenu auteur complet : pas de `<!doctype>`, `<html>`,
`<head>` ni `<body>`, la plateforme les ajoute à la publication.

## Persistance

Les données métier vivent dans le bloc `<script id="paf-state">` du HTML.
L'enregistrement passe par la forme HTML de `artifact.publish()`.

**La forme *files* (`publish({'data/state.json': …})`) n'est pas disponible pour
cet artifact** : le visualiseur la refuse avec `capability_disabled` (vérifié en
production le 27/08/2026). C'est pourtant la bonne solution — elle ne recharge
pas la vue émettrice. Si elle devient disponible un jour, `doSave()` se réduit à
une ligne et tout le mécanisme ci-dessous disparaît.

En attendant, deux précautions encadrent l'écriture HTML :

1. **On ne republie pas la coquille du visualiseur.** Le HTML servi contient un
   bloc de runtime injecté à l'ouverture et une balise `base` datée de la version
   courante. `buildDocument()` les retire pour ne republier que le contenu
   auteur. Les motifs de nettoyage sont assemblés à l'exécution
   (`new RegExp(...)`) : **le code source ne doit jamais contenir en clair une
   séquence que ces expressions pourraient retrouver en lui-même**, sinon un
   nettoyage mutilerait ce fichier au lieu de la coquille.
2. **Le rechargement est rendu invisible.** Un publish HTML recharge toutes les
   vues, celle qui publie comprise. Le contexte de travail (vue, ville, statut,
   recherche, familles, tri, sélection) est donc écrit dans `sessionStorage` à
   chaque rendu et restauré au démarrage, avant le premier `render()`.

## Journal des passages de Claude

`state.journal` est un tableau (12 entrées max, la plus récente en dernier) de
`{date, heure, statut, message}` avec `statut` ∈ `ok` | `rien` | `erreur`.
La Routine de prospection y écrit à chaque passage qui produit quelque chose ou
qui échoue, et la page affiche la dernière entrée sous les bannières
(`renderLastRun`). Une demande qui échoue passe en `statut: "echec"` avec un
`resume` : la page en fait une bannière. Objectif : **aucun échec silencieux**.

## Points ouverts

- `requests` a été vidé par la fusion batch 2 du 27/08 (2 demandes perdues).
