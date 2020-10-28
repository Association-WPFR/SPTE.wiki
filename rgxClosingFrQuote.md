### Guillemet français fermant `»`  
  
```javascript
const rgxClosingFrQuote = new RegExp(`(?<! )${data.closingFrQuote}|${data.closingFrQuote}(?! |\\.|\\,|$)`, 'gmi');
```
(Le caractère 43 est un espace insécable)  

  
***
<p align="center"><a href="./rgxSemiColon"><< rgxSemiColon</a>     |     <a href="./rgxOpenFrQuote">rgxOpenFrQuote >></a></p> 