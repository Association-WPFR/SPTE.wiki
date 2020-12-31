### Point virgule `;`  
  
```javascript
const rgxSemiColon = new RegExp(`(?<!\u00a0|:[a-z0-9.]*?|&[${data.semiColon}a-z0-9#]*?)${data.semiColon}|(?<!:[a-z0-9.]*?|&[${data.semiColon}a-z0-9#]*?)${data.semiColon}(?! )`, 'gmi');
```


  
***
<p align="center"><a href="./rgxColon"><< rgxColon</a>     |     <a href="./rgxClosingFrQuote">rgxClosingFrQuote >></a></p> 