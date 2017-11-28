Avant de se poser la question "notre application est elle bien sécurisée" nous nous sommes demandé "comment le navigateur dans son fonctionnement, sécurise t'il nos données". Dans le but de répondre à cette question nous avons fait de multiples recherches et avons découverts les résultats suivants :

Les mots de passe enregistrés sont enregistrés par le navigateur local. En outre lorsqu'un pop-up nous demandant de mémoriser notre mot de passe apparait à l'écran c'est notre navigateur (installé sur notre machine) qui nous demande de mémoriser ce mot de passe et non le site web lui même.

Il en vas de même pour les marques pages et données local(dont le fonctionnement rappelle celui des session et des cookies)

Pour les cookies ils requièrent une connexion constante à une page web et ce n'est que la page web en question qui peut utiliser les cookies lui appartenant. Il est interdit et en javascript d'écrire un programme qui affiche tous les cookies dans le navigateur car seuls les cookies propre a une connexion(à un nom de domaine) peuvent être utilisé durant l'interaction avec ce domaine.

Comme expliqué dans ce poste :

[Comment lister des cookies(Anglais)](https://stackoverflow.com/questions/3400759/how-can-i-list-all-cookies-for-the-current-page-with-javascript)