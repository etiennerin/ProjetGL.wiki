Le plus important dans la notion de sécurité, n'est pas de savoir comment la créer mais plutôt de savoir si elle ne peut être cassé ( rompu, admettre une faille...). 
Même si l'algorithme utilisé en lui même dans le développement de notre application est difficile a casser, il existe quand même de nombreuse faille dans un système de messagerie avec Node.js.
Dans cette partie du projet nous effectuerons une étude visant a énumérer quelques une de ces failles.
Node.js utilise du Javascript, et faire de la messagerie avec du Javascript créer naturellement quelque petit problème de sécurité, autant du coté client que du coté serveur.

## Pour example du coté client 
malgré le cryptage avec javascript un adversaire pourrait injecter du code javascript malveillant via des serveurs compromis ou des attaques par [cross-side-scripting](https://fr.wikipedia.org/wiki/Cross-site_scripting). Effectivement l'on ne peut pas signer les fichiers javascript (du moins pas avec les exigences du système de questions-reponse system de clés distribuées) et l'on ne peut pas vérifier que le document (envoyé par le client) entier est digne de confiance.Alors un adversaire peut donc voler les clés privées des utilisateurs avant qu'elles ne soient cryptées ou lorsqu'elles sont décryptées grâce au mot de passe de l'utilisateur.    

## Pour résumer
L'exigence de sécurité pour une application tel que la notre ne peut être assurer.
car il existe de nombreuse façons de casser la sécurité d'un serveur de messagerie. 
