### Signe plus `+`  
  
```javascript
const rgxPlusSign = new RegExp(`(?<! |google|^)\\${data.plusSign}|\\${data.plusSign}(?! |$)`, 'gmi');
```
(Le caractère 37 est un espace insécable)  

**Regex générée :**  
```
/(?<! |google|^)\+|\+(?! |$)/gim
```  

**Règle typographique :**  
Une espace insécable avant, une espace après.  

**Détecte :**  
* un signe plus `+` non précédé par une espace insécable  
    **Exceptions :**  
    * s’il est précédé par la chaîne `google`   
    **Ex :** `google+`    
    * s’il débute la chaîne  
* ou un signe plus non suivi par une espace insécable  
    **Exceptions :**
    * s’il termine la chaîne    

       

  
***
<p align="center"><a href="./rgxExclamationPoint"><< rgxExclamationPoint</a>     |     <a href="./rgxQuestionMark">rgxQuestionMark >></a></p> 