### Trois points `…`  

```javascript
const rgxOpenBrace = new RegExp(`(?<! |\\${data.openBrace}|^)\\${data.openBrace}(?!\\${data.openBrace})|\\${data.openBrace}(?=[ | ])`, 'gmi');
```
(Le caractère 130 est un espace insécable)

      
  
***
<p align="center"><a href="./rgxOpenBrace"><< rgxOpenBrace</a>     |     <a href="./rgxPeriod">rgxPeriod >></a></p>  
