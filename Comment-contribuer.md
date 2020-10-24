Pour contribuer, il vous faudra un compte GitHub.  
Si vous n’en avez pas, c'est très simple à créer : [S’inscrire sur GitHub](https://github.com/join).

Si vous n’êtes pas développeur, 2 pages vous seront utiles sur ce dépôt :

* [Le fichier des données : data.js](https://github.com/webaxones/spte/blob/master/data.js)
* [La page des issues](https://github.com/webaxones/spte/issues)

## Le fichier des données
Nommé data.js, il contient 3 types d’informations :  
* un tableau nommé `badWord` qui contient les mots déconseillés ou mal écrits
* chaque caractère spécial analysé par SPTE
* un tableau nommé `fileExtensions` qui contient les extensions de fichiers pour lesquelles SPTE ne doit pas surligner le point lorsqu’il est accolé

C’est dans ce fichier que vous pouvez vérifier si SPTE traite ou non un mot mal écrit ou déconseillé que vous avez trouvé dans une traduction.  
SPTE gère la casse des lettres, il n’est donc pas nécessaire de préciser l’orthographe en minuscule et en majuscule. Par contre il faut lui préciser le singulier et le pluriel : `email` et `emails` sont pour lui 2 mots différents.



## La page des issues
La page des issues est celle sur laquelle vous pouvez :  
* voir si une issue a déjà été créée
* voir les prochaines corrections ou évolutions qui sont prévues
* créer une issue



