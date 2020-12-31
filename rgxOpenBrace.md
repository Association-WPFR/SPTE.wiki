### Accolade ouvrante `{`  

```javascript
const rgxOpenBrace = new RegExp(`(?<! |\\${data.openBrace}|^)\\${data.openBrace}(?!\\${data.openBrace})|\\${data.openBrace}(?=[ |\u00a0])`, 'gmi');
```
      
**Regex générée :**  
```
/(?<! |\{|^)\{(?!\{)|\{(?=[ |\u00a0])/gim
```  


**Règle typographique :**  
Une espace avant, pas d’espace après.
  

**Détecte :**  
* Une accolade ouvrante `{` qui n’est pas précédée par une espace

    **Exceptions :**
    * si elle débute la chaîne  
    * si elle est suivie par une autre accolade ouvrante      
    **Ex :** `{{valeur`  
  
 
* Ou une accolade ouvrante qui est suivie par une espace sécable ou insécable
      
  
***
<p align="center"><a href="./rgxOpenParenthesis"><< rgxOpenParenthesis</a>     |     <a href="./rgxEllipsis">rgxEllipsis >></a></p>  
