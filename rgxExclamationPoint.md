### Point d’exclamation `!`  
  
```javascript
const rgxExclamationPoint = new RegExp(`(?<!\u00a0|^)\\${data.exclamationPoint}|\\${data.exclamationPoint}(?! |$)`, 'gmi');
```
     
**Regex générée :**  
```
/(?<!\u00a0|^)\!|\!(?! |$)/gim
```  

**Règle typographique :**  
Une espace insécable avant, une espace après.  

**Détecte :**  
* un point d’exclamation `!` non précédé par une espace insécable  
    **Exceptions :**  
    * s’il débute la chaîne  
* ou un point d’exclamation non suivi par une espace  
    **Exceptions :**
    * s’il termine la chaîne    

        
***
<p align="center"><a href="./rgxCloseBrace"><< rgxCloseBrace</a>     |     <a href="./rgxPlusSign">rgxPlusSign >></a></p> 