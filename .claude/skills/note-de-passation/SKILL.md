---
name: note-de-passation
description: >
  Rédige une note de passation qui permet de reprendre un projet de la flotte
  « de l'idée au POC » sans perdre le fil : où on en est, ce qui a été décidé,
  ce qui reste ouvert, la prochaine étape. Lisible par une personne qui
  découvre le projet ET exploitable par une nouvelle session Claude. Écrit un
  fichier daté dans passations/. À utiliser dès que l'utilisateur parle de
  passation, de passer la main, de reprendre plus tard, de fin de session, de
  « fais le point », « résume où on en est pour la suite », « je reprends
  demain », « quelqu'un d'autre va continuer », même sans dire le mot
  « passation ».
---

# Note de passation

Une note de passation sert à une chose : que la personne (ou la session
Claude) qui reprend le travail puisse continuer **sans relire toute
l'histoire et sans refaire ce qui a déjà été fait ou tranché**. Elle a deux
lecteurs :

- **un humain** (commanditaire, collègue, dev) qui ne connaît pas
  l'historique : il doit comprendre la situation en 3 minutes ;
- **une nouvelle session Claude** qui n'a aucune mémoire de la conversation :
  elle doit savoir quoi lire, quoi ne pas refaire et par quoi commencer.

Une seule note, en français, sert les deux. On l'obtient en restant concret :
des chemins de fichiers, des décisions formulées en une phrase, des actions
qui commencent par un verbe.

## Étape 1 — Rassembler la matière

Deux sources, dans cet ordre :

1. **La conversation en cours** : ce qui a été demandé, fait, décidé,
   abandonné, ce que l'utilisateur a corrigé ou refusé. C'est souvent la
   seule trace des décisions et de leurs raisons : ne la néglige pas.
2. **Les fichiers du projet** : regarde ce qui existe réellement.
   - `cadrages/`, `veilles/`, `docs/`, `passations/` (notes précédentes),
     `README.md`, `journal-de-bord.md` s'ils existent ;
   - `.claude/agents/` et `.claude/skills/` si la session les a touchés ;
   - `git status` et `git log --oneline -15` pour savoir ce qui est
     enregistré et ce qui ne l'est pas encore.

S'il existe déjà une note dans `passations/` pour le même sujet, lis la plus
récente : la nouvelle note part de là et dit ce qui a changé depuis.

Ne lis pas tout en détail : survole pour savoir ce qui existe et où, et ne
lis à fond que ce qui a bougé pendant la session.

## Étape 2 — Trier : établi ou à vérifier

C'est le point le plus important. Une note de passation qui affirme quelque
chose de faux est pire que pas de note, parce que le suivant lui fait
confiance.

- Est **établi** ce que tu as vu : un fichier ouvert, une commande lancée,
  une décision prise explicitement par l'utilisateur dans la conversation.
- Tout le reste (une hypothèse, un chiffre non sourcé, un livrable dont tu
  n'as pas vérifié le contenu, une intention exprimée mais pas confirmée)
  s'écrit **« à vérifier »**.
- N'invente ni chiffre, ni utilisateur, ni fonctionnalité, ni source. Une
  affirmation de veille garde l'adresse de la page d'où elle vient.
- Ne déclare jamais un livrable « prêt » ou « validé » si l'utilisateur ne
  l'a pas dit lui-même. Écris plutôt « produit, en attente de validation ».
- Ne recopie jamais de clé, mot de passe ou jeton, même s'il est apparu dans
  la conversation. Écris « secret nécessaire : voir <où le trouver> ».

## Étape 3 — Écrire la note

Fichier : `passations/AAAA-MM-JJ-<sujet-court>.md` (date du jour, sujet en
minuscules avec tirets, ex. `passations/2026-12-11-pixelune.md`). Crée le
dossier s'il n'existe pas. S'il existe déjà un fichier du même nom, ajoute
`-2`, `-3`… plutôt que d'écraser.

Utilise ce gabarit. Garde toutes les sections ; si l'une est vide, écris
« Rien à signaler » plutôt que de la supprimer, pour que le lecteur sache que
la question a été examinée.

```markdown
# Passation — <sujet> — <AAAA-MM-JJ>

## En une phrase
<Où en est le projet, en une phrase compréhensible par quelqu'un qui
découvre le projet.>

## Contexte
<2 à 4 lignes : l'idée, pour qui, l'objectif du POC. Renvoie au cadrage
plutôt que de le recopier.>

## Ce qui a été fait
- <Action concrète> → `<chemin du fichier>` (<état : produit, relu,
  validé par l'utilisateur, en attente de validation…>)

## Décisions prises
- <Décision en une phrase> — <pourquoi, en quelques mots> (<qui a tranché,
  ou « à vérifier »>)

## Ce qui a été écarté
- <Piste abandonnée> — <raison>. À ne pas reproposer sans élément nouveau.

## Questions ouvertes
- <Question> — <qui peut répondre, si on le sait>

## Points à vérifier
- <Affirmation non établie, chiffre non sourcé, livrable non relu…>

## Prochaines étapes
1. <Action la plus urgente, commençant par un verbe> (<agent ou personne
   indiqué : cadreur, veilleur, documentaliste, relecteur, utilisateur>)
2. …

## Pour reprendre avec Claude
- Lire d'abord : `<fichier>`, `<fichier>`
- Ne pas refaire : <ce qui est déjà fait ou tranché>
- Première demande suggérée : « <phrase à coller dans une nouvelle
  session> »

## État technique
- Fichiers modifiés non enregistrés (git) : <liste, ou « aucun »>
- Dernier commit : `<hash> <message>`
```

Pourquoi ces sections :
- **Ce qui a été écarté** évite que le suivant reparte sur une piste déjà
  abandonnée : c'est l'information qui se perd le plus vite.
- **Prochaines étapes** désigne qui fait quoi, parce que la flotte répartit
  le travail entre agents.
- **Pour reprendre avec Claude** est la partie écrite pour une session sans
  mémoire : des chemins exacts et une phrase prête à coller.

Reste court : une note de passation se lit, elle ne se feuillette pas. Vise
une page ; renvoie aux fichiers au lieu de les résumer longuement.

## Étape 4 — Rendre la main

Dans le chat, donne :
- le chemin du fichier créé ;
- la phrase « En une phrase » et les prochaines étapes ;
- la liste des points « à vérifier », pour que l'utilisateur puisse les
  corriger tout de suite.

Ne commite pas le fichier toi-même : propose-le, l'utilisateur décide. La
note est un brouillon tant que l'utilisateur ne l'a pas relue.
