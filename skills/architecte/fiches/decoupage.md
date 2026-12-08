# Découper en blocs et en vagues

Entrée : le brief, le cahier des charges remis en forme, les notes d'appel, et les choix déjà faits par Antoine.

## La règle

**1 bloc = 1 session = 1 `/antoine:spec-to-implementation`.**

Un bloc deviendra une spec, puis un plan, puis une PR, menés par un seul agent d'exécution dans une seule session. Pour chaque bloc, demande-toi : un agent qui ne connaît que cette spec et les fichiers communs peut-il la planifier, la coder, la tester et ouvrir sa PR sans dépasser sa fenêtre de contexte ? Si non, coupe.

Un bon bloc :

- livre quelque chose de vérifiable à la fin (un parcours qui marche, une règle testée, un écran conforme à sa maquette) ;
- touche peu d'écrans : en général un à trois, ou une seule partie d'un gros écran (le haut et le bas de l'accueil font deux blocs) ;
- a une seule responsabilité claire : un moteur de règles d'un côté, son interface de l'autre ;
- dépend seulement de blocs placés avant lui ;
- crée les points d'entrée communs (fonctions, tables, composants) que les blocs suivants réutiliseront, et le dit.

Coupe aussi quand un bloc mélange argent ou droits d'accès avec de l'interface : la partie critique mérite sa propre session et ses tests.

## Les vagues

**1 vague = un ensemble de blocs qui forment un tout logique**, dans l'ordre de construction. Chaque vague devient une ligne du devis : son nom doit être compris du client.

- Commence par une vague « Fondations » : initialisation du projet, environnements et déploiement, envoi d'e-mails, identité visuelle, design system.
- Puis les comptes et la sécurité, les référentiels, et les parcours dans l'ordre où l'utilisateur les vit.
- Termine par « Recette et mise en production ».
- Ce qui ne se voit pas (projet, environnements, base, comptes, paiement) se place tôt : ça peut démarrer pendant la validation des maquettes.
- Nomme clairement une vague qui pourrait être mal comprise (par exemple « Offres publicitaires payantes pour les prestataires », pour qu'on ne croie pas qu'Antoine gère la publicité du client).

## Ce que tu rends

```
Vague 1 — <nom>
  1.1 <titre du bloc> : <ce qu'il livre, en une phrase>
  1.2 …

Vague 2 — <nom>
  …

Questions
  1. <question> (je recommande : …)
```

Puis un tableau résumé : vague, nombre de blocs, total. Rythme réaliste pour les délais : 5 à 6 blocs par jour de travail.
