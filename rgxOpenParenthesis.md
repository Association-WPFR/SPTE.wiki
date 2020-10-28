### Parenthèse ouvrante `(`

```javascript
const rgxOpenParenthesis = new RegExp(`(?<![ ]|^)\\${data.openParenthesis}(?!\\%|\\)|s\\)|e\\)|es\\)|nt\\)|vent\\))|(?<!^)\\${data.openParenthesis}(?=[ | ])`, 'gmi');
```
(Le caractère 154 est un espace insécable)  
  
      
**Regex générée :**  
```
/(?<![ ]|^)\((?!\%|\)|s\)|e\)|es\)|nt\)|vent\))|(?<!^)\((?=[ | ])/gim
```   

**Règle typographique :**  
Une espace avant, pas d’espace après.
  

**Détecte :**  
* Une parenthèse ouvrante `(` qui n’est pas précédée par une espace

    **Exceptions :**
    * si elle débute la chaîne
    * si elle est suivie par un pourcentage `%`  
    **Ex :** `<span class="count">(%s`
    * si elle est suivie par une parenthèse fermante `)`  
    **Ex :** `<code>get_flexible()`  
    * si elle est suivie par `s)`  
    **Ex :** `animé(s)`  
    * si elle est suivie par `e)`  
    **Ex :** `validé(e)`  
    * si elle est suivie par `es)`  
    **Ex :** `soldé(es)`  
    * si elle est suivie par `nt)`  
    **Ex :** `réside(nt)`  
    * si elle est suivie par `vent)`  
    **Ex :** `écrit(vent)`  
  
 
* Ou une parenthèse ouvrante qui ne débute pas la chaîne et qui est suivie par une espace sécable ou insécable
      
  
      
  
***
<p align="center"><a href="./rgxOpenHook"><< rgxOpenHook</a>     |     <a href="./rgxOpenBrace">rgxOpenBrace >></a></p>  

