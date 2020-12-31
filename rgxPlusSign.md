### Signe plus `+`  
  
```javascript
const rgxPlusSign = new RegExp(`(?<!\u00a0|google|^)\\${data.plusSign}|\\${data.plusSign}(?! |$)`, 'gmi');
```
  
**Regex générée :**  
```
/(?<!\u00a0|google|^)\+|\+(?! |$)/gim
```  

**Règle typographique :**  
Une espace insécable avant, une espace après.  

**Détecte :**  
* un signe plus `+` non précédé par une espace insécable  
    **Exceptions :**  
    * s’il est précédé par la chaîne `google`   
    **Ex :** `google+`    
    * s’il débute la chaîne  
* ou un signe plus non suivi par une espace  
    **Exceptions :**
    * s’il termine la chaîne    

        
***
<p align="center"><a href="./rgxExclamationPoint"><< rgxExclamationPoint</a>     |     <a href="./rgxQuestionMark">rgxQuestionMark >></a></p> 