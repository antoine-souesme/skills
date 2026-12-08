# La feuille de route

Fichier : `docs/ROADMAP.md`, ignoré par git. C'est ce que le développeur lit en premier pour proposer la suite, et où le graphiste et le développeur ajoutent les évolutions.

```
# Feuille de route <Projet>

Les specs dans l'ordre de réalisation. Une ligne = un bloc = une session = un `/antoine:spec-to-implementation`.

Quand une spec est terminée (PR fusionnée dans `develop`), sa case est cochée et la date ajoutée : `- [x] **1.1 Initialisation du projet** · fait le 18/11/2026`.

## Vague 1 — <nom>

- [ ] **1.1 <titre du bloc>**
  `/antoine:spec-to-implementation docs/specs-initiales/01-01-<nom>.md`

- [ ] **1.2 …**

## Vague 2 — <nom>

…

## Évolutions

Les specs écrites après le démarrage (`docs/specs/`), sans numéro de bloc, dans l'ordre où elles doivent être faites.
```

L'ordre des lignes est l'ordre de réalisation : un bloc n'arrive qu'après ceux dont il dépend.
