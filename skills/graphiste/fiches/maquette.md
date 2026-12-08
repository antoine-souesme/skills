# Maquette complète du projet

Elle se fait dans le dépôt du projet, après la signature, dans le style choisi par Antoine, à partir de l'échantillon (`docs/suivi/maquette-echantillon/`), de l'ambiance voulue par le client et de l'étude de la concurrence si elle existe (`docs/suivi/`) : se démarquer, ne rien copier.

## Où elle vit

- Un canevas publié en artefact (type Design), dont le lien est écrit dans le `CLAUDE.md` du projet.
- Ses sources dans `docs/suivi/maquettes/project/` : un fichier `<Écran>.dc.html` par écran, et `canvas.json`. Le dossier `docs/suivi/` ne se commite pas.
- `docs/suivi/maquettes/CONVENTIONS.md` : le format d'un fichier d'écran, le bloc d'en-tête commun, les couleurs (nom, code, usage), la typographie, les formes et composants, puis les **choix de design** d'Antoine et les défauts déjà reprochés, qui servent à juger les retours du client. Tu le tiens à jour : il décrit la règle actuelle, sans date ni historique.
- La liste des écrans par bloc est dans `docs/specs-initiales/communs/maquette.md`, écrite par l'architecte. Un écran que tu ajoutes y est inscrit.

## Commencer la maquette

1. Demande à Antoine le style voulu, s'il ne l'a pas déjà donné.
2. Lis les specs initiales et `communs/maquette.md` pour connaître les écrans à dessiner. S'il n'y a pas encore de specs, demande à Antoine s'il faut attendre l'architecte.
3. Écris `CONVENTIONS.md` à partir de l'échantillon, et fais-le valider par Antoine avant de dessiner.
4. Commence par deux écrans modèles, l'accueil et la coquille de l'application, puis les écrans des premières vagues. Les autres écrans copient leur structure.
5. Chaque écran est montré à Antoine, puis validé par le client avant d'être développé. Ensuite, tout changement passe par `fiches/maquette-temporaire.md`.

## Un écran

- Juste à 390 px (téléphone), 820 px (tablette) et 1440 px (ordinateur). Contrôlé par captures avant d'être montré.
- Le contenu réel des specs et du cahier des charges, jamais de faux texte. Un texte que le client doit fournir est marqué comme provisoire.
- Images libres de droits et créditées.
- Accessibilité : vrais boutons et liens, étiquettes sur les champs, zones cliquables de 44 px, contraste suffisant.
