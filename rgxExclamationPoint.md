### Point d’exclamation `!`  
  
```javascript
const rgxExclamationPoint = new RegExp(`(?<! |^)\\${data.exclamationPoint}|\\${data.exclamationPoint}(?! |$)`, 'gmi');
```
(Le caractère 45 est un espace insécable)  

      
      
**Regex générée :**  
```
/(?<! |^)\!|\!(?! |$)/gim
```  


**Règle typographique :**  
Une espace insécable avant, une espace après.  

**Détecte :**  
* un point d’exclamation `!`   
    * non précédé par une espace insécable  
    **Exceptions :**  
    * s’il débute la chaîne  
* ou un point d’exclamation non suivi par une espace insécable  
    **Exceptions :**
    * s’il termine la chaîne    

        
***
<p align="center"><a href="./rgxCloseBrace"><< rgxCloseBrace</a>     |     <a href="./rgxPlusSign">rgxPlusSign >></a></p> 