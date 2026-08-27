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

## La Routine de prospection

Une Routine quotidienne (07:15 UTC) relève les demandes `en_attente` de
`state.requests`, cherche, fusionne et republie. Son prompt est autonome : il
contient les familles ICP, les règles de recherche et les schémas JSON, et ne
dépend d'aucun document externe.

### L'environnement d'exécution est critique

`Artifact` **read** va chercher le contenu sur `*.frame.claudeusercontent.com`.
`Artifact` **publish** passe par l'API Anthropic, joignable même sans réseau.
Une Routine dont l'environnement n'autorise pas ce domaine peut donc publier
mais **jamais lire** — elle s'arrête en ~30 s sans rien produire, et un agent
peut être tenté de republier à l'aveugle.

C'est ce qui s'est passé le 27/08 : la Routine tournait dans un environnement
Cowork géré côté serveur, alors que le domaine était autorisé dans
l'environnement personnel « Par défaut » (`env_017d8G23gzhxzbXBARucHXTz`).
L'environnement d'une Routine **n'est pas modifiable après création** : il faut
la recréer en passant `environment_id`.

En cas de panne similaire, le symptôme est net : passages de ~30 s, ~800 tokens
de sortie, profil identique quelle que soit l'entrée, volume de contexte
inchangé qu'il y ait ou non une lecture d'artifact.

## Conventions de l'interface

- **Tris du tableau** : `sortValue()` centralise la valeur triée. `contact` trie
  sur `contact.nom` (le champ est un objet), `famille` sur le libellé et non sur
  la clé `"1".."7"`, `statut` sur l'ordre du pipeline avec les écartés et les
  statuts inconnus rejetés en fin. Les chaînes passent par `localeCompare`.
- **Bannières** : `renderRequests()` est appelé à chaque rendu et ne retire que
  les bannières portant `data-req`. Les bannières système (lecture seule,
  sauvegarde suspendue) sont posées ailleurs et survivent au rendu.
- **URL externes** : `safeUrl()` n'accepte que `http(s)`, `siteUrl()` normalise
  un nom d'hôte nu. Un lien invalide s'affiche en texte, jamais en `<a href>`.
- **Écrire** : `mailto:` NE FONCTIONNE PAS — ces liens ne franchissent pas le
  cadre du visualiseur, qui ne relaie que `http(s)`. Vérifié en production : le
  bouton ne produisait rien. Le code n'en contient plus aucun. À la place, un
  sélecteur « Écrire via » dans l'en-tête (mémorisé en `localStorage`) :
  `copy` (défaut, fonctionne partout) copie « À / Objet / corps » ; `gmail`,
  `outlook`, `outlookperso` produisent une URL de composition webmail en https,
  que le cadre relaie. N'introduis jamais de `mailto:` ici.
- **Saisie manuelle** : le crayon du bloc contact ouvre un éditeur (adresse,
  nature, page de contact). Une adresse saisie ainsi porte `emailManuel: true`
  et la pastille « adresse saisie » ; les passes automatiques ont pour consigne
  de ne jamais l'écraser. L'adresse est validée, et le lien doit être http(s).
- **`contactUrl`** : champ facultatif d'un prospect, page ou formulaire de
  contact. Rendu en bouton « ✎ Formulaire ». C'est la porte de sortie quand
  aucune adresse n'est publiée — une fiche sans email ne doit jamais être une
  impasse.

## Points ouverts

- `requests` a été vidé le 27/08 par un écrasement autorisé : la session ne
  pouvant pas lire la version live a demandé à l'écraser, et deux demandes
  sont parties avec. Le prompt actuel interdit désormais toute publication
  quand la lecture a échoué.
- L'heure écrite dans `journal` par la Routine ne correspond pas à l'heure UTC
  (13:47 relevé pour un passage à 09:56 UTC) — cosmétique, à recaler.
