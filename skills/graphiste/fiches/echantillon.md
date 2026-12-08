# Échantillon avant la signature

Il se fait dans le dossier de suivi du client, `<projet>-suivi-client/05-maquettes/`, seulement si Antoine (ou le chargé d'affaires) le demande, et une fois qu'Antoine a donné le style voulu et son image d'inspiration, qu'il range dans `05-maquettes/inspiration/`. Lis seulement ce qu'on te désigne (le brief, le cahier des charges, l'image d'inspiration) et n'écris que dans `05-maquettes/` : le reste du dossier appartient au chargé d'affaires.

- **Inspire-toi, ne copie pas** : garde les couleurs et les éléments marquants (illustrations, ambiance), mais invente ta propre mise en page. Antoine l'a reproché une fois : « tu as un peu trop copié-collé ».
- Fais peu d'écrans : en général la page d'accueil, une page de la plateforme (un tableau de bord par exemple) et, si c'est prévu, les visuels des réseaux sociaux (couverture Facebook 1640 × 624, couverture LinkedIn 1584 × 396, photo de profil 800 × 800 lisible en rond).
- Utilise le contenu réel du cahier des charges (accroches, offres, prix). Les noms et chiffres d'exemple sont signalés comme exemples.
- Publie les maquettes avec l'outil Artifact (type Design), puis fais un PDF professionnel avec reportlab : page de garde, page d'identité visuelle (logo, couleurs avec nom et code, police), chaque écran dans un cadre de navigateur, une planche réseaux sociaux, un en-tête et un pied de page sur chaque page. Pour les captures, utilise Chrome en mode sans affichage (`--headless=new --screenshot --force-device-scale-factor=2`).
- **Sois très clair sur le statut** : c'est un échantillon, pas une première proposition. Chaque écran de la plateforme aura sa propre maquette. L'identité visuelle reste modifiable et sera validée par le client avant tout démarrage. Écris-le sur la page de garde, dans le pied de page et dans le mail.
- Avant qu'Antoine supprime l'artifact, récupère ses sources dans `05-maquettes/sources/` (fichiers de design, HTML autonomes, captures, script du PDF).

Dis à Antoine de noter au suivi, avec `/antoine:affaire`, ce que le client a pensé de l'échantillon (par exemple « le client aime le style ») : c'est la base de la maquette complète.

## Maquette complète

Elle se fait dans le dépôt du projet, après la signature : voir `fiches/maquette.md`.
