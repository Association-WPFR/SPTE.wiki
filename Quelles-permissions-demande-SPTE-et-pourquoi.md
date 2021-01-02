Lors de l’installation d’SPTE, votre navigateur vous demandera des autorisations ou permissions qui sont visibles sur la page Firefox de l’extension ([Permissions](https://addons.mozilla.org/fr/firefox/addon/spte/)).

* Accéder aux onglets du navigateur
* Accéder à vos données pour translate.wordpress.org

Le message en relation dépendra du navigateur mais ressemblera à ceci : « Cette extension a besoin de consulter votre historique de navigation »

La raison en est simple :

Beaucoup des fonctionnalités proposées par une extension navigateur vont dépendre d’API qui ont besoin de permissions.

SPTE ne s’active que sur translate.wordpress.org et pour ce faire, 2 déclarations sont faites dans le [manifest](https://github.com/webaxones/spte/blob/master/manifest.json) :
`"content_scripts": [{
		"matches": ["https://translate.wordpress.org/*"],`
