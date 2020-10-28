### Trois points `…`  

```javascript
const rgxEllipsis = new RegExp(`(?<=[ | ])[${data.ellipsis}]|[${data.ellipsis}](?=[a-z]|[0-9]| $| $)`, 'gmi');
```
(Les caractères 40 et 98 sont des espaces insécables)

      
  
***
<p align="center"><a href="./rgxOpenBrace"><< rgxOpenBrace</a>     |     <a href="./rgxPeriod">rgxPeriod >></a></p>  
