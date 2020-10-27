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
Un crochet ouvrant `[` qui n’est pas précédé par une espace   

**Exceptions :**
* si il est précédé par un autre crochet ouvrant  
    **Ex : 1<sup>er</sup>** `[[valeur`  
* si il débute la chaîne
 
  
      
  
***
<p align="center"><a href="./rgxSlash"><< rgxSlash</a>     |     <a href="./rgxOpenParenthesis">rgxOpenParenthesis >></a></p>  

