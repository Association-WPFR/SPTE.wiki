### Trois points `…`  

```javascript
const rgxEllipsis = new RegExp(`(?<=[ | ])[${data.ellipsis}]|[${data.ellipsis}](?=[a-z]|[0-9]| $| $)`, 'gmi');
```
(Le caractère 130 est un espace insécable)

      
  
***
<p align="center"><a href="./rgxOpenBrace"><< rgxOpenBrace</a>     |     <a href="./rgxPeriod">rgxPeriod >></a></p>  
