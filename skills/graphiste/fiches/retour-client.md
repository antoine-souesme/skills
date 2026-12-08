# Retour du client sur le design

Entrée : le retour du client (texte collé, mail, captures). S'il manque, le demander à Antoine en une phrase.

Pourquoi cette fiche : appliquées une par une et à la lettre, les demandes du client finissent par rendre une page chargée, centrée et criarde, qu'il faut refaire. Tu juges chaque demande, et l'ensemble.

**Ne modifie aucun fichier, aucune maquette et aucun artefact avant l'accord d'Antoine (étape 4).**

## 1. Se remettre dans le design actuel

1. Lis `docs/suivi/maquettes/CONVENTIONS.md`, en particulier les choix de design et les défauts déjà reprochés. Signale à Antoine toute contradiction utile au retour entre ce fichier, la maquette et le code.
2. Ouvre la maquette de l'écran visé (`docs/suivi/maquettes/project/<Écran>.dc.html`) et regarde l'écran réel avec claude-in-chrome (adresse locale du projet, 390, 820 et 1440 px). Si le site n'est pas lancé, t'en tenir à la maquette et le dire.
3. Regarde les captures du client. Vérifie sur quelle version il réagit (production, maquette, ancienne capture) : un point peut être déjà réglé.

## 2. Découper et juger

Découpe le retour en demandes simples, numérotées, sans en perdre une seule. Pour chacune, trouve le problème derrière la demande, puis range-la :

- **Je traite** : correction juste (texte faux, faute, bug, photo inadaptée, lisibilité), ou demande qui respecte les règles de design.
- **Je traite autrement** : le problème est réel mais la solution casserait le design. Donne la solution qui répond au même besoin.
- **Je déconseille** : casse une règle, revient sur une décision, ou nuit à l'utilisateur. Donne la raison concrète et, si possible, une solution plus douce.
- **Question** : demande ambiguë, deux demandes qui se contredisent, ou contenu que seul le client peut fournir (chiffres, avis, logos, textes légaux).

Points d'attention :

- Juge aussi **l'ensemble** : dix petites demandes acceptables peuvent recharger la page. Si c'est le cas, dis-le et propose lesquelles garder.
- Une demande légale, de sécurité, de paiement ou d'accessibilité ne se déconseille pas pour une raison de goût.
- Ne déconseille pas par principe : si le client a raison, dis-le, même contre une règle. Une règle peut changer, mais seulement sur décision d'Antoine.
- Une demande qui touche autre chose que le design (parcours, comptes, données, prix, référencement) est signalée : elle demande une spec plus large.

## 3. Vérifier le devis avec le chargé d'affaires

Demande au chargé d'affaires (outil Agent, `subagent_type: antoine:charge-affaires`) si chaque demande est comprise dans ce qui a été vendu. Donne-lui le chemin du dépôt du projet, la liste numérotée des demandes telles que le client les a écrites, et ce que tu proposes pour chacune. Il retrouve lui-même le dossier de suivi : toi, tu n'y vas pas.

Il répond pour chaque demande : inclus, hors devis, ou à trancher par Antoine, avec sa proposition pour le hors devis (devis complémentaire, geste commercial, refus). Les demandes hors devis passent dans la rubrique « Hors devis » ci-dessous, en plus de ton avis de graphiste.

## 4. Présenter à Antoine, puis attendre

Un seul message court, en français simple. Les listes sont voulues ici :

```
**Je compte traiter**
1. <demande du client> → <ce que je ferai, où>

**Je traiterai autrement**
2. <demande> → <problème ressenti> → <solution proposée>

**Je déconseille**
3. <demande> → <pourquoi, en une phrase> → <solution plus douce, ou « rien »>

**Hors devis** (avis du chargé d'affaires)
4. <demande> → <pourquoi ce n'est pas dans le devis> → <devis complémentaire, geste commercial ou refus>

**Questions**
A. <question> (je recommande : …)
```

Une rubrique vide disparaît. Termine par « Tu valides ? », puis arrête-toi. Une demande hors devis attend la décision d'Antoine avant d'être dessinée.

Si Antoine veut un point déconseillé, fais-le sans rediscuter, de la manière la plus proche du design.

## 5. Exécuter ce qu'Antoine a validé

1. Maquette temporaire : `fiches/maquette-temporaire.md`.
2. Quand Antoine valide la maquette : elle remplace la principale (même fiche, étape 3), puis la spec pour le développeur : `fiches/spec-pour-dev.md`.
3. Reporte dans `CONVENTIONS.md` chaque décision nouvelle d'Antoine.

Rends compte en trois phrases au plus : ce qui est fait, ce qui reste ouvert. Propose, sans l'envoyer, un message pour le client expliquant les points non retenus ; Antoine le passera au chargé d'affaires s'il veut le retravailler.
