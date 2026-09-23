### Virgule `,`  
  
```javascript
const rgxComma = new RegExp(`(?<=[ |\u00a0])\\${data.comma}|\\${data.comma}(?=[a-zÀ-ú]| $|\u00a0$)`, 'gmi');
```
      
**Regex générée :**  
```
/(?<=[ |\u00a0])\,|\,(?=[a-zÀ-ú]| $|\u00a0$)/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* une virgule `,` précédée par une espace sécable ou insécable  

* ou une virgule suivie par des lettres ou une espace finale sécable ou insécable

Il est ainsi possible de saisir des virgules précédées et suivies de chiffres      
**Ex :** `Noto Serif:400,400i,700,700i`  
**Ex :** `3,5 grammes`
 
      
  
  
***
<p align="center"><a href="./rgxPeriod"><< rgxPeriod</a>     |     <a href="./rgxCloseHook">rgxCloseHook >></a></p>  