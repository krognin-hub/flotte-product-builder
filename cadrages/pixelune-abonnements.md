# Cadrage : gestion des abonnements logiciels de Studio Pixelune

> Statut : v2, validée par le porteur du projet le 10/12/2026. Validation de Léa : à vérifier. Questions ouvertes 1 à 5 : encore à trancher.

## Réponses reçues

| Question | Réponse |
|---|---|
| Que doit faire l'agent ? | Tout : inventaire, alertes, qui utilise quoi, repérer l'inutile, résilier. |
| Où sont les traces des abonnements ? | Dans le logiciel de comptabilité. |
| Qui reçoit le résultat, sous quelle forme ? | Léa et vous, par un récap mensuel envoyé par mail. |

## 1. Idée reformulée

Un agent qui lit chaque mois les dépenses d'abonnements enregistrées dans la comptabilité de Studio Pixelune. Il envoie à Léa et à vous un récap par mail : ce que l'agence paie, les renouvellements à venir, qui utilise quoi, ce qui semble inutile. Il prépare aussi les résiliations.

**Hypothèse de travail sur « tout » :** l'agent couvre bien les cinq fonctions, mais il ne résilie rien lui-même. Il prépare la résiliation et c'est Léa qui la fait. Ce choix tient à trois raisons :
- une résiliation est difficile à annuler ;
- elle demande d'accéder aux comptes de chaque outil ;
- aucune règle ne dit encore qui a le droit de décider.

C'est à valider (question 1).

**Deux conséquences des réponses, à garder en tête :**
- **La comptabilité ne dit pas qui utilise quoi.** Elle enregistre en principe un fournisseur, un montant et une date de paiement. Elle ne sait pas qui se sert de l'outil. Le « qui utilise quoi » demande donc une autre source (question 3).
- **Un récap mensuel peut arriver trop tard.** Pour un abonnement annuel, la date limite pour résilier tombe parfois bien avant la date de renouvellement. Le récap doit donc annoncer les échéances plusieurs semaines ou mois à l'avance. Le délai exact reste à fixer (question 4).

## 2. Canvas

| Problème et utilisateurs | Solution et valeur | Contraintes, risques et mesure du succès |
|---|---|---|
| **Problème** : personne ne sait combien l'agence paie en abonnements, ni qui les utilise. Un renouvellement oublié a coûté 1 400 €. | **Solution** : l'agent lit les données comptables et en tire un inventaire. Il envoie un récap mensuel par mail avec les échéances à venir et des recommandations. Il prépare les résiliations, que Léa valide. | **Contraintes** : une seule source, la comptabilité. Le logiciel et son mode d'export sont à vérifier. |
| **Destinataires** : Léa (gérante, elle décide) et vous (porteur du projet). | **Valeur** : ne plus subir de renouvellement non voulu. Connaître le coût réel. Couper ce qui ne sert pas. | **Risques** : des abonnements absents de la compta (payés par carte personnelle puis remboursés ?), à vérifier. Dates de renouvellement devinées à partir des paiements passés, donc pas toujours justes. Données financières sensibles. Une résiliation par erreur. |
| **Équipe** : 9 personnes qui utilisent les outils. Le rôle de chacun est à vérifier. | **Ce qui existe aujourd'hui** : rien d'établi, à vérifier. | **Succès** : à fixer avec Léa. Piste : aucun renouvellement non voulu pendant le test, et un inventaire que Léa juge complet. |

## 3. User stories

**US1. Inventaire tiré de la comptabilité**
En tant que Léa, je veux la liste des abonnements tirée de la comptabilité, afin de savoir ce que l'agence paie.
- Étant donné un export de la comptabilité, quand l'agent le lit, alors chaque abonnement apparaît avec son fournisseur, son montant, sa périodicité et la date de son dernier paiement.
- Étant donné une information absente de la compta, quand l'agent la rencontre, alors il écrit « à vérifier » au lieu de la deviner.
- Étant donné l'inventaire, quand le total est affiché, alors une mention précise qu'il ne couvre que ce qui passe par la compta.

**US2. Récap mensuel par mail**
En tant que Léa (ou vous), je veux recevoir chaque mois un récap par mail, afin de tout voir sans aller chercher.
- Étant donné le jour d'envoi fixé (à vérifier), quand il arrive, alors Léa et vous recevez le même mail.
- Étant donné le récap, quand on le lit, alors on y trouve : le coût mensuel et le coût annuel estimés, les nouveaux abonnements, ceux qui ont disparu, les échéances à venir et les recommandations.

**US3. Échéances annoncées assez tôt**
En tant que Léa, je veux voir les renouvellements à venir assez tôt pour résilier à temps, afin d'éviter un autre renouvellement à 1 400 €.
- Étant donné un abonnement annuel, quand sa date de renouvellement estimée tombe dans les prochains mois (horizon à fixer), alors il apparaît en tête du récap avec le montant et la date.
- Étant donné une date déduite des paiements passés, quand elle est affichée, alors elle est marquée « estimée ».

**US4. Qui utilise quoi**
En tant que Léa, je veux savoir qui utilise chaque abonnement, afin de repérer ceux qui ne servent à personne.
- Étant donné un abonnement, quand aucune personne ne lui est associée, alors le récap le signale « utilisateurs à vérifier ».
- Étant donné la source choisie (question 3), quand une personne est associée à un outil, alors la source de cette information est indiquée. L'agent n'invente aucune attribution.

**US5. Recommandations**
En tant que Léa, je veux que l'agent me signale les abonnements en double ou sans utilisateur, afin de décider quoi couper.
- Étant donné deux abonnements qui servent au même usage (par exemple deux outils de visio), quand l'agent les détecte, alors il les signale comme doublon possible, avec ses raisons.
- Étant donné une recommandation, quand elle est affichée, alors c'est une proposition : l'agent ne change rien de lui-même.

**US6. Résiliation préparée, validée par Léa**
En tant que Léa, je veux que l'agent prépare la résiliation d'un abonnement que j'ai décidé de couper, afin de la faire vite et sans rien oublier.
- Étant donné un abonnement à couper, quand Léa le demande, alors l'agent lui donne la date limite pour résilier (si elle est connue, sinon « à vérifier ») et les étapes à suivre.
- Étant donné une résiliation préparée, quand Léa ne l'a pas encore validée, alors rien n'est envoyé à l'éditeur et aucun réglage n'est modifié.

## 4. Périmètre du POC

**Dedans**
- Lecture d'un export de la comptabilité, déposé à la main chaque mois (US1). C'est plus simple et plus sûr qu'un accès direct au logiciel.
- Récap mensuel par mail à Léa et à vous (US2, US3).
- « Qui utilise quoi » par une méthode simple, à choisir (US4).
- Recommandations, sous forme de propositions seulement (US5).
- Préparation des résiliations (US6).

**Dehors**
- **Résiliation faite par l'agent lui-même** : elle est difficile à annuler et demande des accès aux comptes des outils. À rouvrir après le POC si Léa le souhaite.
- **Accès direct, par API, au logiciel de compta ou à la banque** : l'export manuel suffit pour vérifier l'idée et limite l'exposition des données financières.
- **Mesure automatique de l'usage dans chaque outil** (dernières connexions, etc.) : il faudrait un accès administrateur à chaque outil.
- **Négociation avec les éditeurs, comparaison d'offres** : c'est le rôle du veilleur, et ce n'est pas demandé.
- **Alertes envoyées entre deux récaps** : à ajouter seulement si l'horizon du récap ne suffit pas.

## 5. Questions ouvertes

1. **Résiliation (bloquant).** Vous avez répondu « tout ». L'agent doit-il résilier lui-même, ou préparer la résiliation et laisser Léa la faire, comme le propose ce cadrage ?
2. **La comptabilité (bloquant).** Quel logiciel ? Peut-on en exporter un fichier ? Tous les abonnements y passent-ils, y compris ceux payés par carte personnelle puis remboursés en note de frais ?
3. **Qui utilise quoi (bloquant pour US4 et US5).** D'où viendra l'information : une déclaration de chaque personne de l'équipe, les listes d'utilisateurs dans les consoles d'administration des outils, ou autre chose ?
4. **Calendrier du récap.** Quel jour du mois, et combien de temps à l'avance faut-il annoncer les renouvellements ?
5. **Cas de test et réussite.** Quel outil a coûté les 1 400 € ? Il servira de premier test. Et quel résultat vous ferait dire que le POC a réussi ?
