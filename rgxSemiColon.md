### Point virgule `;`  
  
```javascript
const rgxSemiColon = new RegExp(`(?<! |:[a-z0-9.]*?|&[${data.semiColon}a-z0-9#]*?)${data.semiColon}|(?<!:[a-z0-9.]*?|&[${data.semiColon}a-z0-9#]*?)${data.semiColon}(?! )`, 'gmi');
```
(Le caractère 38 est un espace insécable)  


  
***
<p align="center"><a href="./rgxColon"><< rgxColon</a>     |     <a href="./rgxClosingFrQuote">rgxClosingFrQuote >></a></p> 