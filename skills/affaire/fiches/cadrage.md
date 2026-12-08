# Cadrage

## Comprendre et remettre en forme

1. Lis le brief et le cahier des charges fournis, range-les dans `01-sources/`.
2. Remets le cahier des charges en markdown propre : titres, listes, citations, tableaux. Corrige seulement les fautes de frappe, ne change pas le fond.
3. Liste les incohérences relevées et rends la main.

## Découper en blocs et en vagues

Le découpage est le métier de l'architecte : demande-le-lui avec l'outil Agent (`subagent_type: antoine:architecte`). Donne-lui les chemins complets du brief, du cahier des charges remis en forme, des notes d'appel s'il y en a, et ce que tu sais déjà des choix d'Antoine. Il ne connaît rien de la conversation.

Il te rend les blocs, numérotés N.n et regroupés en vagues, et ses questions. Tu ne changes pas son découpage : si Antoine veut le modifier, redemande-le à l'architecte.

Écris ensuite `02-cadrage/CADRAGE_V1.md` :

- Une partie « Comprendre le produit » : rôles, parcours, modèle économique.
- Les vagues et leurs blocs, tels que l'architecte les a rendus. **1 bloc = 1 session Claude Code** ; **1 vague = un ensemble de blocs qui forment un tout logique**, et chaque vague devient une ligne du devis.
- Une partie « Questions » : celles auxquelles le cahier des charges répond déjà, puis les questions ouvertes, numérotées, y compris celles de l'architecte.
- En fin de fichier, un tableau résumé : vague, nombre de blocs, total.

Nomme clairement les vagues qui pourraient être mal comprises. Par exemple, une vague de publicité vendue aux prestataires s'appelle « Offres publicitaires payantes pour les prestataires », pour qu'on ne croie pas qu'Antoine gère la publicité du client.

Le cadrage est interne : il peut parler de blocs et de vagues. Il ne part jamais tel quel chez le client.

Quand une précision du client change le découpage (un bloc à ajouter, à scinder, à retirer), redemande l'avis de l'architecte avant de toucher aux vagues.

## Faire vivre le cadrage

- Chaque précision du client qui change le contenu d'un bloc y est reportée, avec le détail qu'il a donné (listes de réponses, libellés, exemples).
- Quand une question ouverte est réglée (par un mail, un appel, une image du client), barre-la et écris la réponse avec la date : `~~**Question**~~ : réglé le 13/11. <réponse>`.
- Après un appel, Antoine écrit ses notes dans `APPEL.md`. Reporte dans le cadrage la partie qu'il marque « à ajouter au cadrage », et rien d'autre sans qu'il le demande.
- Rythme réaliste à garder en tête pour les délais : 5 à 6 blocs par jour de travail. Tout ce qui ne se voit pas (projet, environnements, base de données, comptes, paiement) peut démarrer avant la validation des maquettes.
