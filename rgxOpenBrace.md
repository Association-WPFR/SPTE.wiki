### Accolade ouvrante `{`  

```javascript
const rgxOpenBrace = new RegExp(`(?<! |\\${data.openBrace}|^)\\${data.openBrace}(?!\\${data.openBrace})|\\${data.openBrace}(?=[ | ])`, 'gmi');
```
(Le caractère 130 est un espace insécable)

      
      
**Regex générée :**  
```
/(?<! |\{|^)\{(?!\{)|\{(?=[ | ])/gim
```  

      
  
***
<p align="center"><a href="./rgxOpenParenthesis"><< rgxOpenParenthesis</a>     |     <a href="./rgxEllipsis">rgxEllipsis >></a></p>  
