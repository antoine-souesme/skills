# Les specs initiales

Tout va dans `docs/specs-initiales/`, dossier ignoré par git. Les sources sont dans `docs/suivi/` : cahier des charges, cadrage (le découpage y est), `DEMARRAGE.md`, exemples du client.

## 1. Les fichiers communs (`communs/`)

Ils décrivent le projet. Chaque agent d'exécution les lit avant sa spec. Écris-les d'abord et fais-les valider par Antoine.

- **`technique.md`** : les outils (tableau rôle → outil), les conventions (langue de l'interface et du code, montants, dates, sécurité, migrations, textes provisoires), git, tests et vérification, le glossaire et le modèle de données de référence, les dépendances entre vagues, les réglages administrables, les adresses des pages. Il fixe aussi les points d'entrée communs créés par chaque bloc.
- **`regles-metier.md`** : les acteurs, les règles d'or, les prix du produit du client (exacts), les droits, les statuts, les notifications, la confidentialité.
- **`maquette.md`** : le lien du canevas et des sources, ce qui fait foi (la maquette n'ajoute pas de périmètre), et le tableau des écrans par bloc. Les règles visuelles sont dans `docs/suivi/maquettes/CONVENTIONS.md`, tenu par le graphiste : n'en recopie rien.

## 2. Une spec par bloc

Nom : `docs/specs-initiales/VV-BB-<nom>.md` (vague et bloc sur deux chiffres, nom court en minuscules et tirets). Écris-les vague par vague, et fais valider chaque vague par Antoine avant la suivante.

Une spec ne décrit que son bloc. Elle contient, dans cet ordre :

```
# Bloc V.B — <titre>

> Vague V — <nom> · Dépend de : <blocs> · Maquette : <écrans et parties> · CDC : <§> · Décisions : <références>

## Pourquoi
## Objectifs
## Hors périmètre          ce qui ressemble à ce bloc mais va ailleurs, avec le bloc qui le fait
## À éviter absolument
## Contraintes             outils, coquilles, points d'entrée communs à utiliser
## Approches envisagées    s'il y a un vrai choix, et celle retenue
## Ce qui est décidé       parcours et comportement, règles, données, écrans, e-mails
## Laissé au développeur
## Critères d'acceptation  vérifiables : état en base, accès accordé ou refusé, montant, écran conforme
## En attente du client    contenus à fournir, marqués provisoires dans le code
## Une fois le bloc terminé  points d'entrée créés pour la suite
```

Un encadré « Décision d'Antoine » en tête d'une spec l'emporte sur le reste de la spec.

Les tests suivent la règle du projet (`fiches/regles-projet.md`) : on ne demande des tests que pour ce qui est critique.

## 3. Vérifier avant de rendre

- Chaque exigence du cahier des charges est dans un bloc, ou dans une question.
- Aucun bloc ne dépend d'un bloc placé après lui.
- Chaque écran de la maquette a son bloc, et chaque bloc d'interface a ses écrans.
- Chaque bloc tient dans une session (`fiches/decoupage.md`).
