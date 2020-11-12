Le code d’SPTE est actuellement composé de 5 fichiers JavaScript :

## [spte.js](https://github.com/webaxones/spte/blob/master/spte.js)
Fichier principal comprenant les fonctions de traitement.

## [helpers.js](https://github.com/webaxones/spte/blob/master/helpers.js)
Helpers : fonctions utilisées fréquemment.

## [styles.js](https://github.com/webaxones/spte/blob/master/styles.js)
Styles globaux utilisés par SPTE.

## [regex.js](https://github.com/webaxones/spte/blob/master/regex.js)
Expressions régulières.

## [data.js](https://github.com/webaxones/spte/blob/master/data.js)
Données : tous les mots et caractères analysés par SPTE.

## Spécificités des WebExtensions :
Les fichiers sont déclarés dans la clé `content_scripts` du [manifest.json](https://github.com/webaxones/spte/blob/master/manifest.json).
Les fichiers sont injectés dans la page dans l’ordre indiqué dans la clé `content_scripts` ce qui permet à un script d’accéder aux variables et fonctions déclarées dans le script précédent :

```javascript  
"content_scripts": [{  
    "js": ["data.js", "regex.js", "styles.js", "helpers.js", "spte.js"]  
}]  
```
 
