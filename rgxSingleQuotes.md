```javascript
const rgxSingleQuotes = new RegExp('(?<!href\\=|href\\=\'[a-z0-9.]*?|%[a-z])\u0027(?!%)', 'gm');
```
Regex générée :  
`/(?<!href\=|href\='[a-z0-9.]*?|%[a-z])'(?!%)/gm`

Détecte :  
Une apostrophe droite

Exceptions :
* si elle est précédée par `href=` **Cas :** `href='page`
Sauf si elle est précédée par `href=`, ou précédée par `href='` éventuellement suivi de lettres ou de chiffres ou d’un point, ou précédée par le signe `%` éventuellement suivi d’une lettre