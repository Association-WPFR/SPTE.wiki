### Virgule `,`  
  
```javascript
const rgxComma = new RegExp(`(?<=[ | ])\\${data.comma}|\\${data.comma}(?=[a-zÀ-ú]| $| $)`, 'gmi');
```
(Les caractères 37 et 86 sont des espaces insécables)  


  
***
<p align="center"><a href="./rgxPeriod"><< rgxPeriod</a>     |     <a href="./rgxCloseHook">rgxCloseHook >></a></p>  