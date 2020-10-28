### Point `.`  

```javascript
const rgxPeriod = new RegExp(`(?<= | )\\${data.period}(?!${fileExtensions})|(?<![a-z0-9\\${data.period}]*?)\\${data.period}(?=[a-z])|\\${data.period}( $| $)`, 'gmi');
```
(Les caractères 37 et 154 sont des espaces insécables)

  
***
<p align="center"><a href="./rgxEllipsis"><< rgxEllipsis</a>     |     <a href="./rgxComma">rgxComma >></a></p>  