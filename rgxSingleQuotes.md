```javascript
const rgxSingleQuotes = new RegExp('(?<!href\\=|href\\=\'[a-z0-9.]*?|%[a-z])\u0027(?!%)', 'gm');
```
Regex générée :  
```
/(?<!href\=|href\='[a-z0-9.]*?|%[a-z])'(?!%)/gm
```
**Règle : ** 
Les traductions doivent utiliser l’apostrophe typographique ou courbe `’` et non l’apostrophe droite `'`.

**Détecte : ** 
Une apostrophe droite.

**Exceptions :**
* si elle est précédée par `href=`  
    **Ex :** `href='page`  
* si elle est précédée par `href='` éventuellement suivi de lettres ou de chiffres ou d’un point  
    **Ex :** `href='page2.html'`    
* si elle est précédée par le signe `%` éventuellement suivi d’une lettre  
    **Ex :** `%s'`  
    
