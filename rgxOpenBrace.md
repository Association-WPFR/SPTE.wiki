### Accolade ouvrante `{`  

```javascript
const rgxOpenBrace = new RegExp(`(?<! |\\${data.openBrace}|^)\\${data.openBrace}(?!\\${data.openBrace})|\\${data.openBrace}(?=[ | ])`, 'gmi');
```
(Le caractère 130 est un espace insécable)

      
  
***
<p align="center"><a href="./rgxOpenParenthesis"><< rgxOpenParenthesis</a>     |     <a href="./rgxSpaceAfter">rgxSpaceAfter >></a></p>  
