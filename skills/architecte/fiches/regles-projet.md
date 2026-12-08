# Les règles de travail du projet

Tu les poses au démarrage, après les specs initiales. Elles guident tous les agents qui travailleront dans le dépôt. Fais-les valider par Antoine.

## `.gitignore`

Ajoute, si elles manquent :

```
docs/specs-initiales/
docs/specs/
docs/suivi/
docs/superpowers/
docs/ROADMAP.md
.claude/
```

Ajoute le reste selon le projet, avec l'accord d'Antoine.

## `docs/suivi/DETTE.md`

Crée-le avec cet en-tête, s'il n'existe pas :

```markdown
# Dette technique

Registre des points mis de côté pendant l'exécution des plans. Un point y entre quand il est identifié puis délibérément différé, pas quand il est corrigé. Ce fichier n'est pas un historique : une entrée résolue en sort.

## Format

Une entrée par point, la plus récente en haut.

### <titre court>

- **Bloc** : numéro du bloc, ou nom de la spec d'évolution.
- **Origine** : plan ou tâche d'où le point sort.
- **Ce qui est différé** : l'état courant, décrit tel quel.
- **Pourquoi** : la raison du report.
- **Ce qu'il faudrait faire** : la piste de correction, assez précise pour être reprise sans rouvrir l'analyse.
```

## `CLAUDE.md`

Écris-le en français, court, en remplaçant les `<…>` par ce que le projet a décidé. Il ne cite jamais le dossier de suivi, ni rien de commercial. Les parties :

```markdown
# CLAUDE.md

<Le projet en deux phrases : ce qu'il fait, pour qui. La pile technique en une ligne.> Le `README.md` donne les prérequis, les scripts et les variables d'environnement.

## Commandes

<Les commandes de développement, de vérification (ce que lance la CI), de tests et de base de données.> Toute commande longue se lance en arrière-plan.

## Git

Une branche `feature/<nom-de-la-spec>` par spec, créée depuis `develop`, et une PR vers `develop`. Jamais de commit direct sur `develop` ni sur `main`, jamais de PR vers `main` sans demande d'Antoine.

## Tests

On ne teste que ce qui est critique : <ce qui l'est pour ce projet, par exemple l'argent, les comptes et les accès, les données personnelles, les règles métier dont l'erreur serait grave>. Pas de test pour la mise en page, les textes ou les animations. Aucun test ne vérifie une phrase ou un libellé : on vérifie l'effet (état en base, accès accordé ou refusé, montant, donnée absente). Un test fragile ou sans valeur est supprimé plutôt que réparé.

## Specs et suivi (hors dépôt)

`docs/specs-initiales/`, `docs/specs/`, `docs/suivi/`, `docs/superpowers/` et `docs/ROADMAP.md` sont ignorés par git : ne jamais les commiter.

- Les specs initiales (`docs/specs-initiales/VV-BB-nom.md`, une par bloc) décrivent le travail à faire, pas le projet : un agent ne lit que celle de sa tâche, après `docs/specs-initiales/communs/`, qui décrit le projet. Elles ne changent plus après le démarrage.
- Un encadré « Décision d'Antoine » en tête d'une spec l'emporte sur le reste de la spec.
- Toute spec écrite ensuite (évolution, retour du client, demande d'Antoine) va dans `docs/specs/<nom>.md`, avec sa ligne dans la partie « Évolutions » de `docs/ROADMAP.md`, sans numéro de bloc. Sa branche est `feature/<nom>`.
- À la fusion d'une PR dans `develop`, cocher sa ligne de `docs/ROADMAP.md` avec la date.
- Les points volontairement différés vont dans `docs/suivi/DETTE.md`, au format écrit en tête du fichier.

Pas d'historique dans `docs/` : seulement ce qui sert au projet aujourd'hui. Les fichiers communs décrivent l'état actuel, sans date : quand une règle change, on remplace l'ancien texte.

## Maquette

Tout travail qui touche l'interface se fait avec la maquette sous les yeux (`docs/suivi/maquettes/project/<Écran>.dc.html`, canevas <lien de l'artefact>), et la respecte : même mise en page, mêmes textes, icônes et formes, tailles et couleurs semblables à l'œil. Les seuls écarts permis sont ceux écrits dans la spec. Un plan cite, pour chaque tâche d'interface, l'écran et la partie de la maquette à reproduire. Avant de rendre la tâche, l'agent compare une capture de son écran à la maquette (claude-in-chrome, 390, 820 et 1440 px) et corrige les écarts visibles.

Tout changement visible que la maquette ne montre pas passe d'abord par une maquette temporaire faite par le graphiste (`/antoine:graphiste`) et validée par Antoine. Le code ne change qu'après.

## Architecture

<Les points d'entrée et conventions que tout agent doit connaître : variables d'environnement, accès à la base, tâches planifiées, etc. Complété au fil des blocs de fondation.>
```

Le développeur complète « Commandes » et « Architecture » au fil des blocs de fondation : laisse ces parties courtes au démarrage.
