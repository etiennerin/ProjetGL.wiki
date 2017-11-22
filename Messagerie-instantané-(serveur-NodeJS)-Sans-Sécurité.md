Dans cette partie nous allons nous interesser a la création d'une messagerie instantané avec NodeJS.

Pour cette partie nous avons décidé d'utiliser un protocole utilisant la connexion full-duplex, afin de ( [Le protocole WebSocket](https://fr.wikipedia.org/wiki/WebSocket) ). ce protocole nous a permis de rendre notre serveur de Messagerie temps-réel (càd avec une communication bidirectionnelle entre le client et le serveur).
Les application utilisé dans cette partie du projet on été NodeJS et NPM (Module installé en même temps que NodeJS).

1- Nous avons dans un premier temps crée un fichier `package.json` avec les informations de base sur notre programme.
2-puis on a crée un dossier `/public` pour la partie cliente ( voir code).
3-pour notre serveur on a utilisé le port 3000 et on a renvoyer le contenu du dossier `/public` aux utilisateurs le serveur ce trouve dans le fichier `server.js` ( voir code) .
