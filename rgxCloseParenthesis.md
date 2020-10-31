### Parenthèse fermante `)`  
  
```javascript
const rgxCloseParenthesis = new RegExp(`(?<= | |\\([a-d]|\\([f-r]|\\([t-z])\\${data.closeParenthesis}|(?<!\\%[a-z]|\\(s|\\(e|\\(es|\\(nt|\\(vent)\\${data.closeParenthesis}(?=[a-zÀ-ú0-9]| )`, 'gmi');
```
(Les caractères 47 et 187 sont des espaces insécables)  


     
      
**Regex générée :**  
```
/(?<= | |\([a-d]|\([f-r]|\([t-z])\)|(?<!\%[a-z]|\(s|\(e|\(es|\(nt|\(vent)\)(?=[a-zÀ-ú0-9]| )/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* une parenthèse fermante `)`   
    * précédée par une espace sécable ou insécable  
    * ou précédée par une parenthèse ouvrante suivie d’une lettre, exceptées les lettres `e` et `s`   
    **Ex :** `affiché(e)`  
* ou une parenthèse fermante `)`   
    * suivie par une lettre ou un chiffre ou une espace insécable  
    **Exceptions :**
    * si elle est précédée par `(s`  
    **Ex :** `animé(s)`  
    * si elle est précédée par `(e`  
    **Ex :** `validé(e)`  
    * si elle est précédée par `(es`  
    **Ex :** `soldé(es)`  
    * si elle est précédée par `(nt`  
    **Ex :** `réside(nt)`  
    * si elle est précédée par `(vent`  
    **Ex :** `écrit(vent)`  


        



  
***
<p align="center"><a href="./rgxCloseHook"><< rgxCloseHook</a>     |     <a href="./rgxCloseBrace">rgxCloseBrace >></a></p>  