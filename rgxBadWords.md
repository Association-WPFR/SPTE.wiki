### Mots déconseillés ou mal orthographiés  

```javascript
const rgxBadWords = new RegExp(`(?<=[\\s,.:;"']|^)${data.badWord.map(escapeRegExp).join('(?=[\\s,.:;"\']|$)|(?<=[\\s,.:;"\']|^)')}(?=[\\s,.:;"']|$)`, 'gmi');
```  

**Regex générée (limitée à 2 mots pour l’exemple) :**  

```
/(?<=[\s,.:;"']|^)email(?=[\s,.:;"']|$)|(?<=[\s,.:;"']|^)emails(?=[\s,.:;"']|$)/gim
```  
(Les boundaries ne peuvent pas être utilisées dans ce cas à cause des exceptions)  
  
  
**Règle typographique :**  
Les traducteurs doivent suivre les indications du [glossaire officiel](https://translate.wordpress.org/locale/fr/default/glossary/) et respecter la langue française.

**Détecte :**  

Un mot de la liste [badWord](https://github.com/webaxones/spte/blob/master/data.js#L2) (ne respectant pas la règle typographique) qui est précédé et suivi par :  
* un espace sécable ou insécable
* une virgule `,`
* un point `.`
* deux points `:`
* un point-virgule `;`
* un guillemet double `"`
* une apostrophe droite `'`

**Exceptions :**  
* si le mot débute la chaîne (il n’est donc précédé de rien)
* si le mot termine la chaîne (il n’est donc suivi de rien)



***
<p align="center"><a href="./rgxSingleQuotes">rgxSingleQuotes >></a></p>