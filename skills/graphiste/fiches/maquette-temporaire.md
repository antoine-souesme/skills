# Maquette temporaire

Tout changement visible de l'interface (mise en page, textes, couleurs, images, logo, animation, écran nouveau), demandé par Antoine, par le client ou par le développeur, passe par une maquette temporaire. La maquette principale et le code ne bougent qu'après la validation d'Antoine.

1. **Copier.** Copie l'écran en `<Écran>Temp.dc.html` (plus ses versions tablette et ordinateur si elles existent) dans `docs/suivi/maquettes/project/`. Pour un écran nouveau, crée directement `<Écran>Temp.dc.html` en suivant `CONVENTIONS.md`. Ajoute-le au canevas sur une page « En attente de validation », avec un titre daté. Vérifie les hauteurs dans `canvas.json` et la taille d'aperçu de l'écran.
2. **Contrôler et montrer.** Captures à 390, 820 et 1440 px : rien ne se chevauche, rien ne déborde, l'animation est regardée à plusieurs instants. Relis la page entière, pas seulement la partie touchée : reste-t-elle cohérente avec le reste de la maquette et ses conventions ? Publie l'artefact en `patch`, donne le lien à Antoine, puis attends. Ses retours se font sur la maquette temporaire.
3. **Validée explicitement par Antoine** (une validation distincte de son accord sur la liste des demandes) : le contenu passe dans `<Écran>.dc.html` (même nom, pour garder les liens), en local et dans l'artefact. Les fichiers `Temp` et leurs planches sont supprimés. Les parties communes (en-tête, pied de page, logo) sont reportées sur les autres écrans. Puis `fiches/spec-pour-dev.md`.
4. **Refusée** : supprime seulement les fichiers `Temp` et leurs planches.

Le code ne change qu'ensuite, par le développeur.
