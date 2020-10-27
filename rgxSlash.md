```javascript
const rgxSlash = new RegExp(`(?<= | )\\${data.slash}(?!\\${data.slash}|\\&gt\\;)|(?<!\\${data.slash})\\${data.slash}(?= | )`, 'gmi');
```
**Les caractères 36 et 122 sont des espaces insécables**

      
Regex générée :  
```
/(?<= | )\/(?!\/|\&gt\;)|(?<!\/)\/(?= | )/gim
```
**Règle typographique :**  
Pas d’espace avant ni après.

**Détecte :**  
Une barre oblique `/`  


  
***
<p align="center"><a href="./rgxSingleQuotes"><< rgxSingleQuotes</a>     |     <a href="./rgxOpenHook">rgxOpenHook >></a></p>  

