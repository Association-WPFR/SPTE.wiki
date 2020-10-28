### Accolade fermante `}`  
  
```javascript
const rgxCloseBrace = new RegExp(`(?<=[ | ])\\${data.closeBrace}|(?<!\\${data.closeBrace})\\${data.closeBrace}(?=[a-z]|[0-9]| $| $)`, 'gmi');
```
(Les caractères 42 et 129 sont des espaces insécables)  




  
***
<p align="center"><a href="./rgxCloseParenthesis"><< rgxCloseParenthesis</a>     |     <a href="./rgxExclamationPoint">rgxExclamationPoint >></a></p>  