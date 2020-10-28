### Deux points `:`  
  
```javascript
const rgxColon = new RegExp(`(?<! |&lt;.*?|hh|mm|aaaa|\\d{1}|\\d{2})${data.colon}(?! |\\/{2}|\\d{3}|\\-\\) |\\-\\) |\\-\\)$|\\) |\\) |\\)$)|(?<!&lt;.*?|hh|mm|aaaa|\\d{1}|\\d{2})${data.colon}(?! |\\/{2}|\\d{3}|\\-\\) |\\-\\) |\\-\\)$|\\) |\\) |\\)$|$)`, 'gmi');
```
(Les caractères 34, 115, 133, 224 et 242 sont des espaces insécables)  


  
***
<p align="center"><a href="./rgxQuestionMark"><< rgxQuestionMark</a>     |     <a href="./rgxSemiColon">rgxSemiColon >></a></p> 