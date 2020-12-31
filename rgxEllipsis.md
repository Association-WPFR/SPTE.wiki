### Points de suspension `…`  

```javascript
const rgxEllipsis = new RegExp(`(?<=[ |\u00a0])\\${data.ellipsis}|\\${data.ellipsis}(?=[a-zÀ-ú0-9]| $|\u00a0$)`, 'gmi');
```
      
**Regex générée :**  
```
/(?<=[ |\u00a0])\…|\…(?=[a-zÀ-ú0-9]| $|\u00a0$)/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* des points de suspension `…` précédés par une espace sécable ou insécable  
* ou des points de suspension `…` suivis par des lettres ou des chiffres ou une espace finale sécable ou insécable  
     
  
***
<p align="center"><a href="./rgxOpenBrace"><< rgxOpenBrace</a>     |     <a href="./rgxPeriod">rgxPeriod >></a></p>  
