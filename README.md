# Plugin Claude Code « antoine »

Les skills d'Antoine Souesme pour travailler sur les ERP GKFA, réunis dans un plugin Claude Code.

## Installation

Dans Claude Code, ajouter la marketplace puis installer le plugin :

```
/plugin marketplace add antoine-souesme/skills
/plugin install antoine@antoine
```

Redémarrer ensuite Claude Code. Les skills s'appellent avec le préfixe `antoine:`, par exemple `/antoine:suivi-github`.

Les mêmes commandes existent hors de Claude Code :

```bash
claude plugin marketplace add antoine-souesme/skills
claude plugin install antoine@antoine
```

## Mise à jour

Une fois les modifications envoyées sur `main`, récupérer la nouvelle version puis redémarrer Claude Code :

```bash
claude plugin marketplace update antoine
claude plugin update antoine@antoine
```

Pensez à augmenter `version` dans `.claude-plugin/plugin.json` à chaque publication : sans changement de version, les postes déjà installés gardent l'ancienne.

## L'agence

Quatre agents, chacun dans son métier. On appelle celui dont on a besoin par sa commande ; il se présente (`>>> Agent …`), lit l'état du travail et dit ce qui attend. Les règles communes sont dans `agence.md`.

| Commande | Agent | Modèle | Rôle |
| --- | --- | --- | --- |
| `/antoine:architecte` | Architecte | Opus 5.5, effort élevé | Découpage en blocs (1 bloc = 1 session = 1 `spec-to-implementation`), specs initiales, feuille de route, règles de travail du projet. |
| `/antoine:dev` | Développeur | Opus 5.5, effort moyen | Lit la feuille de route, propose et lance la spec suivante, ou plusieurs d'affilée ; dette, tickets, mise en production. |
| `/antoine:graphiste` | Graphiste | Opus 5.5, effort moyen | Échantillon, maquettes, retours du client sur le design, maquette temporaire, spec pour le développeur. |
| `/antoine:affaire` | Chargé d'affaires | Opus 5.5, effort moyen | Suivi du client dans `<projet>-suivi-client/` : mails, demandes, cadrage, devis, annexe, contrat, PV de recette, factures. |

Les agents se consultent entre eux sans faire le travail des autres : le développeur commande un écran au graphiste, le graphiste demande au chargé d'affaires ce qui est dans le devis, le chargé d'affaires demande le découpage à l'architecte. Pour cela, chacun existe aussi comme agent (`agents/`) : `antoine:architecte`, `antoine:developpeur`, `antoine:graphiste`, `antoine:charge-affaires`.

Le modèle et l'effort d'une commande valent pour le tour où elle est lancée. Pour garder l'agent et son modèle toute la session : `claude --agent antoine:architecte` (ou un autre).

## Skills inclus

Ils restent appelables seuls, sans passer par un agent. Ce sont les outils du développeur.

| Skill | Rôle |
| --- | --- |
| `deploy-production` | Mise en production du projet. |
| `discord` | Envoie un message dans le canal Discord normal d'un ERP GKFA. |
| `handle-dept` | Traite les points de dette mis de côté pendant l'exécution d'un plan. |
| `handoff` | Vérifie qu'un plan peut être repris par un autre agent dans une nouvelle session. |
| `launching-agent` | Lance un agent Claude Code en sous-agent, en arrière-plan, sur un prompt autoportant. |
| `loop-spec-to-implementation` | Enchaîne plusieurs specs avec `spec-to-implementation`, en attendant la fusion de chacune. |
| `prepare-for-compact` | Sauvegarde l'état de la session avant une compaction. |
| `spec-to-implementation` | Enchaîne plan, handoff et lancement de l'agent d'exécution (en sous-agent) à partir d'une spec. |
| `spec-to-plan` | Rédige un plan d'implémentation à partir d'une spec. |
| `suivi-github` | Trie et traite les issues ouvertes du dépôt. |

## Développement

Pour tester une modification sans la publier, lancer Claude Code avec le dossier local :

```bash
claude --plugin-dir /chemin/vers/ce/depot
```

Vérifier le plugin avant de l'envoyer :

```bash
claude plugin validate .
```
