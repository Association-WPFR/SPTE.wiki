Lors de l’installation d’SPTE, votre navigateur vous demandera des autorisations ou permissions qui sont visibles sur la page Firefox de l’extension ([Permissions](https://addons.mozilla.org/fr/firefox/addon/spte/)).

* Accéder aux onglets du navigateur
* Accéder à vos données pour translate.wordpress.org

Le message en relation dépendra du navigateur mais ressemblera à ceci : « Cette extension a besoin de consulter votre historique de navigation »

La raison en est simple :

Beaucoup des fonctionnalités proposées par une extension navigateur vont dépendre d’API qui ont besoin de permissions.

SPTE ne s’active que sur translate.wordpress.org et pour ce faire, 2 déclarations sont faites dans le [manifest](https://github.com/webaxones/spte/blob/master/manifest.json) :  
`"content_scripts": [{ "matches": ["https://translate.wordpress.org/*"],...`  
qui demande de n’exécuter le script que sur cette URL  
  
et `"page_action": { "show_matches": ["https://translate.wordpress.org/*"]...`  
qui demande de n’afficher l’action de page, c’est à dire l’icône d’SPTE dans la barre d’adresse ou à côté, uniquement sur cette URL.  

Mais ça n’est pas suffisant : 
2 permissions spécifiques sont déclarées : 
`"permissions": ["storage", "tabs"]` 
 
La première, storage, permet de pouvoir enregistrer en local vos paramètres. Sans ça il ne serait juste pas possible de proposer des paramètres.  

La seconde, tabs, permet à l’extension de lire l’URL de l’onglet actif. Parce que même si page_action a fait en sorte que l’icône n’apparaisse que sur translate.wordpress.org, il faut un code spécifique que l’on peut retrouver dans le fichier [background.js](https://github.com/webaxones/spte/blob/master/background.js) qui va déclencher l’affichage de la popup proposant les paramètres sur l’URL de Translate, et son masquage ailleurs (sur tous les autres sites).

**En résumé :** SPTE ne fait que comparer l’URL présente dans votre barre d’adresse avec celle de translate.wordpress.org pour savoir si vous êtes sur Translate, ou si vous n’y êtes pas et exécute son code et affiche l’icône et la popup des paramètres en fonction. 