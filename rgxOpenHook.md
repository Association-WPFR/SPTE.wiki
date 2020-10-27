```javascript
const rgxOpenHook = new RegExp(`(?<! |\\${data.openHook}|^)\\${data.openHook}(?!\\${data.openHook})|\\${data.openHook}(?=[ | ])`, 'gmi');
```
**Le caractère 125 est un espace insécable**  
  
      
Regex générée :  
```
/(?<! |\[|^)\[(?!\[)|\[(?=[ | ])/gim
```
**Règle typographique :**  
Une espace avant, pas d’espace après.

**Détecte :**  
* Un crochet ouvrant `[` précédée par une espace sécable ou insécable  
      
  
***
<p align="center"><a href="./rgxSlash"><< rgxSlash</a>     |     <a href="./rgxOpenParenthesis">rgxOpenParenthesis >></a></p>  

