# Donner le travail au développeur

Quand Antoine a validé une maquette, le changement devient une spec que le développeur lance avec `/antoine:spec-to-implementation`.

## Écrire la spec

Utilise `superpowers:brainstorming` pour l'écrire, avec ces réglages :

- Le design est déjà validé : les questions portent seulement sur ce qui n'est pas visible dans la maquette (comportement, cas limites, données), une à la fois, et seulement si la maquette ne répond pas.
- La spec va dans `docs/specs/<nom>.md` (nom court en minuscules et tirets), pas dans `docs/superpowers/specs/` ni dans `docs/specs-initiales/`. Ces dossiers ne se commitent pas : ne commite pas la spec.
- Arrête-toi une fois la spec écrite et relue : pas de plan d'implémentation, c'est le travail du développeur.

La spec contient :

- **En-tête** : une ligne avec les écrans de la maquette touchés (`docs/suivi/maquettes/project/<Écran>.dc.html`), le lien de l'artefact et les specs déjà développées qu'elle modifie.
- **Pourquoi** : le problème que le changement règle, en deux phrases.
- **Ce qui change**, écran par écran : la partie de la maquette à reproduire, les textes exacts, ce qui disparaît.
- **Hors périmètre** et **À éviter** : ce qui ne doit pas bouger.
- **Vérification** : comparer l'écran à la maquette avec claude-in-chrome à 390, 820 et 1440 px.

Rien de commercial dans la spec : ni prix, ni « hors devis », ni décision d'Antoine sur le devis.

## Inscrire la spec dans la feuille de route

Ajoute une ligne à la feuille de route du projet (`docs/suivi/ROADMAP.md`, ou `docs/specs-initiales/ROADMAP.md` sur les anciens projets), dans la partie « Évolutions » (crée-la à la fin si elle n'existe pas), au format des autres lignes, sans numéro de bloc :

```
- [ ] **<Titre court>**
  `/antoine:spec-to-implementation docs/specs/<nom>.md`
```

Dis ensuite à Antoine, en une ligne, que la spec est prête et que `/antoine:dev` la lui proposera. Si Antoine te demande de lancer le développeur tout de suite, lance-le avec l'outil Agent (`subagent_type: antoine:developpeur`) en lui donnant le chemin de la spec.
