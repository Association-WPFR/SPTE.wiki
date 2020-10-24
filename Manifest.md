Le manifest sert , entre autres, à déclarer au navigateur les métadonnées et les fonctionnalités de l’extension.

Le manifest d’SPTE déclare une même URL dans 2 clés :

```javascript
"page_action": {
    "show_matches": ["https://translate.wordpress.org/*"]
},
```  
pour demander au navigateur de n’afficher le logo de l’extension que sur ces adresses web.

```javascript
    "content_scripts": { "matches": ["https://translate.wordpress.org/*"] },
```  
pour demander au navigateur de n’exécuter le code de l’extension que sur ces adresses web.


