Pour contribuer, il vous faudra un compte GitHub.  
Si vous n’en avez pas, c’est très simple à créer : [S’inscrire sur GitHub](https://github.com/join).

Si vous n’êtes pas développeur, 2 pages vous seront utiles sur ce dépôt :

* [Le fichier des données : rules.js](https://github.com/Association-WPFR/SPTE/blob/main/utils/rules.js)
* [La page des issues](https://github.com/Association-WPFR/SPTE/issues)

## Le fichier des données
Ces données (anciennement dans un fichier data.js séparé, fusionné dans rules.js depuis la migration WXT) contiennent 3 types d’informations :  
* un tableau nommé `badWord` qui contient les mots déconseillés ou mal écrits
* chaque caractère spécial analysé par SPTE
* un tableau nommé `fileExtensions` qui contient les extensions de fichiers pour lesquelles SPTE ne doit pas surligner le point lorsqu’il est accolé

C’est dans ce fichier que vous pouvez vérifier si SPTE traite ou non un mot mal écrit ou déconseillé que vous avez trouvé dans une traduction.  
SPTE gère la casse des lettres, il n’est donc pas nécessaire de préciser l’orthographe en minuscule et en majuscule. Par contre il faut lui préciser le singulier et le pluriel : `email` et `emails` sont pour lui 2 mots différents.

C’est également dans ce fichier que vous pouvez vérifier si une extension de fichier est traitée par SPTE : pour rappel, le point ne doit pas être suivi par un caractère, SPTE se sert donc de cette liste d’extensions comme exceptions à cette règle.



## La page des issues
La page des issues est celle sur laquelle vous pouvez :  
* voir si une issue a déjà été créée
* voir les prochaines corrections ou évolutions qui sont prévues
* créer une issue


## Comment créer une issue
En cliquant sur le bouton vert `New Issue`.  
En écrivant en français.  
Essayez de mettre un titre explicite afin que l’on puisse retrouver l’issue facilement.  
Essayez surtout de mettre un exemple dans le corps du message afin qu’il soit simple à reproduire.  
Si vous avez l’URL d’une traduction avec une erreur, indiquez-là. Si l’erreur a déjà été corrigée, reproduisez dans le message le texte qui posait problème.  
Il peut s’agit d’un mot à ajouter à la liste des badWords, d’un caractère qu’SPTE n’analyse pas correctement, bref, plus vous laisserez de détails mieux ce sera.

## Contribuer en tant que développeur
Depuis la migration vers WXT, plus besoin de charger l’extension à la main dans le navigateur : le mode développement s’en charge.

Prérequis : Node.js (version exacte dans `.nvmrc`), npm. Détails complets dans [CONTRIBUTING.md](https://github.com/Association-WPFR/SPTE/blob/main/CONTRIBUTING.md).

Effectuez le processus de fork habituel pour la contribution à un projet GitHub, puis récupérez le code en local.

Lancez `npm install` pour installer les dépendances, puis `npm run dev` (Chrome) ou `npm run dev:firefox` (Firefox) : le navigateur s’ouvre automatiquement avec SPTE déjà chargé. Le code se recharge tout seul à chaque modification, pas besoin de retourner sur l’écran des extensions ni de rafraîchir quoi que ce soit à la main.

Avant de proposer une modification, lancez `npm test` pour vérifier que les tests passent.
