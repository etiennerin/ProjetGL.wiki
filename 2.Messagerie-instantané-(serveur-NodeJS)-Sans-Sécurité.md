Dans cette partie nous allons nous interesser a la création d'une messagerie instantané avec NodeJS.

Pour cette partie nous avons décidé d'utiliser un protocole utilisant la connexion full-duplex, afin de réaliser la partie back-end ( [Le protocole WebSocket](https://fr.wikipedia.org/wiki/WebSocket) ). ce protocole nous a permis de rendre notre serveur de Messagerie temps-réel (c'est à dire avec une communication bidirectionnelle entre le client et le serveur).
Les application utilisé dans cette partie du projet ont été NodeJS et NPM (Module installé en même temps que NodeJS permettant le téléchargement des modules d'après un fichier packages.json).

1. Nous avons dans un premier temps crée un fichier `package.json` avec les informations et dépendances de base sur notre programme.
2. puis nous avons crée un dossier `/public` pour la partie client ( voir code).
3. pour notre serveur nous avons utilisé le port 3000 et nous avons renvoyer le contenu du dossier `/public` aux utilisateurs le serveur se trouve dans le fichier `server.js` ( voir code) .
