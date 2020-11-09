### Barre oblique `/`  

```javascript
const rgxSlash = new RegExp(`(?<= | )\\${data.slash}(?!\\${data.slash}|\\&gt\\;|\\}{2}|\\]{2})|(?<!\\${data.slash})\\${data.slash}(?= | )`, 'gmi'); 
```
(Les caractères 36 et 136 sont des espaces insécables)

      
**Regex générée :**  
```
/(?<= | )\/(?!\/|\&gt\;|\}{2}|\]{2})|(?<!\/)\/(?= | )/gim
```  

**Règle typographique :**  
Pas d’espace avant ni après.

**Détecte :**  
* Une barre oblique `/` précédée par une espace sécable ou insécable  
**Exceptions :**
    * si elle est suivie par une autre barre oblique (pour un commentaire)  
    **Ex :** ` // Commentaire...`
    * si elle est suivie par `&gt;` pour les balises auto-fermantes  
    **Ex :** `&lt;br /&gt;` (qui à l’affichage donne `<br />`)  
    * si elle est suivie par `}}` pour les passages de paramètre  
    **Ex :** `{{rule /}}`  
    * si elle est suivie par `]]` pour les passages de paramètre  
    **Ex :** `[[filter /]]`  
  
 
* Ou une barre oblique `/` non précédée par une autre barre oblique et suivie par une espace sécable ou insécable  
    **Ex :** ` / ` ou `https:/ `
  
***
<p align="center"><a href="./rgxSingleQuotes"><< rgxSingleQuotes</a>     |     <a href="./rgxOpenHook">rgxOpenHook >></a></p>  

