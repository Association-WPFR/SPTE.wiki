### Virgule `,`  
  
```javascript
const rgxComma = new RegExp(`(?<=[ | ])\\${data.comma}|\\${data.comma}(?=[a-zÀ-ú]| $| $)`, 'gmi');
```
(Les caractères 37 et 86 sont des espaces insécables)  

  
  
      
      
**Regex générée :**  
```
/(?<=[ | ])\,|\,(?=[a-zÀ-ú]| $| $)/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* une virgule `,` non précédée par une espace sécable ou insécable  

* ou une virgule suivi par des lettres ou une espace finale sécable ou insécable

Il est ainsi possible de saisir des virgules précédées et suivies de chiffres      
**Ex :** `Noto Serif:400,400i,700,700i`  
**Ex :** `3,5 grammes`
 
      
  
  
***
<p align="center"><a href="./rgxPeriod"><< rgxPeriod</a>     |     <a href="./rgxCloseHook">rgxCloseHook >></a></p>  