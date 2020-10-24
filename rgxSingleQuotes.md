```javascript
const rgxSingleQuotes = new RegExp('(?<!href\\=|href\\=\'[a-z0-9.]*?|%[a-z])\u0027(?!%)', 'gm');
```
Regex générée :  
`/(?<!href\=|href\='[a-z0-9.]*?|%[a-z])**'**(?!%)/gm`