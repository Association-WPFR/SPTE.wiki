### Guillemet français fermant `»`  
  
```javascript
const rgxClosingFrQuote = new RegExp(`(?<! )${data.closingFrQuote}|${data.closingFrQuote}(?! |\\.|\\,| \\?| \\!| \\:| \\;|$)`, 'gmi');
```
(Les caractères 43, 103, 108, 113, 118 sont des espaces insécables)  


**Regex générée :**  
```
/(?<! )»|»(?! |\.|\,| \?| \!| \:| \;|$)/gim
```  

**Règle typographique :**  
Une espace insécable avant, une espace après.  

**Détecte :**  
* un guillemet français fermant `»` non précédé par une espace insécable  
    
* ou un guillemet fermant non suivi par une espace  
    **Exceptions :**
    * s’il est suivi par un point `.`    
    **Ex :** `phrase ».`    
    * s’il est suivi par une virgule `,`    
    **Ex :** `phrase »,`    
    * s’il est suivi par une espace insécable suivie par un point d’interrogation `?`    
    **Ex :** `phrase » ?`         
    * s’il est suivi par une espace insécable suivie par un point d’exclamation `!`    
    **Ex :** `phrase » !`         
    * s’il est suivi par une espace insécable suivie par deux points `:`    
    **Ex :** `phrase » :`         
    * s’il est suivi par une espace insécable suivie par un point virgule `;`    
    **Ex :** `phrase » ;`         


***
<p align="center"><a href="./rgxSemiColon"><< rgxSemiColon</a>     |     <a href="./rgxOpenFrQuote">rgxOpenFrQuote >></a></p> 