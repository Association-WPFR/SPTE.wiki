### Crochet Ouvrant `[`

```javascript
const rgxOpenHook = new RegExp(`(?<! |\\${data.openHook}|^)\\${data.openHook}(?!\\${data.openHook})|\\${data.openHook}(?=[ | ])`, 'gmi');
```
(Le caractère 125 est un espace insécable)  
  
      
**Regex générée :**  
```
/(?<! |\[|^)\[(?!\[)|\[(?=[ | ])/gim
```  

**Règle typographique :**  
Une espace avant, pas d’espace après.
  

**Détecte :**  
* Un crochet ouvrant `[` qui n’est pas précédé par une espace et qui n’est pas suivi par un autre crochet ouvrant

    **Exceptions :**
    * si il est précédé par un autre crochet ouvrant  
    **Ex :** cas du second crochet dans `[[valeur`  
    * si il débute la chaîne
 
* Ou un crochet ouvrant qui est suivi par une espace sécable ou insécable
      
  
***
<p align="center"><a href="./rgxSlash"><< rgxSlash</a>     |     <a href="./rgxOpenParenthesis">rgxOpenParenthesis >></a></p>  

