### Guillemet français ouvrant `«`  
  
```javascript
const rgxOpenFrQuote = new RegExp(`(?<! |^)[${data.openFrQuote}]|[${data.openFrQuote}](?! |$)`, 'gmi');
```
(Le caractère 90 est un espace insécable)  



  
***
<p align="center"><a href="./rgxClosingFrQuote"><< rgxClosingFrQuote</a></p> 