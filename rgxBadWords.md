```javascript
const rgxBadWords = new RegExp(`(?<=[\\s,.:;"']|^)${data.badWord.map(escapeRegExp).join('(?=[\\s,.:;"\']|$)|(?<=[\\s,.:;"\']|^)')}(?=[\\s,.:;"']|$)`, 'gmi');
```
Regex générée (limitée à 2 mots pour l’exemple) :  

```
/(?<=[\s,.:;"']|^)email(?=[\s,.:;"']|$)|(?<=[\s,.:;"']|^)emails(?=[\s,.:;"']|$)/gim
```
**Règle typographique :**  
Les traducteurs doivent suivre les indications du [glossaire officiel](https://translate.wordpress.org/locale/fr/default/glossary/) et bien évidemment respecter la langue française.

**Détecte :**  
Un mot de la liste badWords (ne respectant donc pas la règle typographique) qui est précédé par :  
* un espace sécable ou insécable
* une virgule `,`
* un point `.`
* deux points `:`
* un point-virgule `;`
* un guillemet double `"`
* une apostrophe droite `'`


**Exceptions :**  
Les boundaries ne peuvent pas être utilisées dans ce cas.  

.  
.  


***
<p align="center"><a href="./rgxSingleQuotes">rgxSingleQuotes >></a></p>