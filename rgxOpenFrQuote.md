### Guillemet français ouvrant `«`  
  
```javascript
const rgxOpenFrQuote = new RegExp(`(?<! |^)[${data.openFrQuote}]|[${data.openFrQuote}](?! |$)`, 'gmi');
```
(Le caractère 90 est un espace insécable)  


**Regex générée :**  
```
/(?<! |^)[«]|[«](?! |$)/gim
```  

**Règle typographique :**  
Une espace avant, une espace insécable après.  

**Détecte :**  
* un guillemet français ouvrant `«` non précédé par une espace  
    **Exceptions :**
    * s’il débute la chaîne    
    
* ou un guillemet ouvrant non suivi par une espace insécable  
    **Exceptions :**
    * s’il termine la chaîne    
    

  
***
<p align="center"><a href="./rgxClosingFrQuote"><< rgxClosingFrQuote</a></p> 