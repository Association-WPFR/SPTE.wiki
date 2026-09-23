Lors de l’installation d’SPTE, votre navigateur vous demandera des autorisations ou permissions qui sont visibles sur la page Firefox de l’extension ([Permissions](https://addons.mozilla.org/fr/firefox/addon/spte/)).

* Accéder aux onglets du navigateur
* Accéder à vos données pour translate.wordpress.org

Le message en relation dépendra du navigateur mais ressemblera à ceci : « Cette extension a besoin de consulter votre historique de navigation »

La raison en est simple :

Beaucoup des fonctionnalités proposées par une extension navigateur vont dépendre d’API qui ont besoin de permissions.

SPTE ne s’active que sur translate.wordpress.org et pour ce faire, 2 déclarations sont faites :

Le script de contenu déclare ses `matches` directement dans [`spte.content.js`](https://github.com/Association-WPFR/SPTE/blob/main/entrypoints/spte.content.js) :
`matches: ["https://translate.wordpress.org/*"]`
qui demande de n’exécuter le script que sur cette URL. WXT génère à partir de là le `content_scripts` du manifest final.

Contrairement à l’ancienne version (Manifest V2, `page_action`), SPTE utilise maintenant l’API `action` de Manifest V3 : l’icône est toujours présente dans la barre d’extensions, mais activée/désactivée par du code dans [`background.js`](https://github.com/Association-WPFR/SPTE/blob/main/entrypoints/background.js) selon l’onglet actif. Il n’y a plus de déclaration statique `show_matches` dans le manifest.

Mais ça n’est pas suffisant :
2 permissions spécifiques sont déclarées dans [`wxt.config.js`](https://github.com/Association-WPFR/SPTE/blob/main/wxt.config.js) :
`permissions: ['storage', 'tabs']`

La première, storage, permet de pouvoir enregistrer en local vos paramètres. Sans ça il ne serait juste pas possible de proposer des paramètres.

La seconde, tabs, permet à l’extension de lire l’URL de l’onglet actif. C’est ce code de `background.js` qui compare cette URL à translate.wordpress.org pour activer ou désactiver l’icône et déclencher l’affichage de la popup des paramètres.

**En résumé :** SPTE ne fait que comparer l’URL présente dans votre barre d’adresse avec celle de translate.wordpress.org pour savoir si vous êtes sur Translate, ou si vous n’y êtes pas et exécute son code et affiche l’icône et la popup des paramètres en fonction.
