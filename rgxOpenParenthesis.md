### Parenthèse ouvrante `(`

```javascript
const rgxOpenParenthesis = new RegExp(`(?<![ ]|^)\\${data.openParenthesis}(?!\\%|\\)|s\\)|e\\)|es\\)|nt\\)|vent\\))|(?<!^)\\${data.openParenthesis}(?=[ | ])`, 'gmi');
```
(Le caractère 154 est un espace insécable)  
  
      
**Regex générée :**  
```
/(?<![ ]|^)\((?!\%|\)|s\)|e\)|es\)|nt\)|vent\))|(?<!^)\((?=[ | ])/gim
```  

      
  
***
<p align="center"><a href="./rgxOpenHook"><< rgxOpenHook</a>     |     <a href="./rgxOpenBrace">rgxOpenBrace >></a></p>  

