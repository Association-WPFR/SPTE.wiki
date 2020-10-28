### Crochet fermant `]`  
  
```javascript
const rgxCloseHook = new RegExp(`(?<=[ | ])\\${data.closeHook}|(?<!\\${data.closeHook})\\${data.closeHook}(?=[a-z]|[0-9]| $| $)`, 'gmi');
```
(Les caractères 41 et 125 sont des espaces insécables)  




  
***
<p align="center"><a href="./rgxComma"><< rgxComma</a>     |     <a href="./rgxCloseParenthesis">rgxCloseParenthesis >></a></p>  