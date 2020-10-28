### Point d’interrogation `?`  
  
```javascript
const rgxQuestionMark = new RegExp(`(?<! |\\/|\\.php|\\/[a-z0-9\\-\\#\\.\\_]*?|^)\\${data.questionMark}|(?<!\\/|\\.php|\\/[a-z0-9\\-\\#\\.\\_]*?|^)\\${data.questionMark}(?! |$)`, 'gmi');
```
(Le caractère 41 est un espace insécable)  


  
***
<p align="center"><a href="./rgxPlusSign"><< rgxPlusSign</a>     |     <a href="./rgxColon">rgxColon >></a></p> 