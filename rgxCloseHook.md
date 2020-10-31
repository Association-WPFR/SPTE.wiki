### Crochet fermant `]`  
  
```javascript
const rgxCloseHook = new RegExp(`(?<=[ | ])\\${data.closeHook}|(?<!\\${data.closeHook})\\${data.closeHook}(?=[a-zÀ-ú0-9]| $| $)`, 'gmi');
```
(Les caractères 41 et 125 sont des espaces insécables)  

     
      
**Regex générée :**  
```
/(?<=[ | ])\]|(?<!\])\](?=[a-zÀ-ú0-9]| $| $)/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* un crochet fermant `]` non précédé par une espace sécable ou insécable  

* ou un crochet fermant suivi par des lettres, des chiffres ou par une espace finale sécable ou insécable

    **Exceptions :**
    * s’il est précédé par un autre crochet fermant   
    **Ex :** `[[valeur]]texte`    (cas du deuxième crochet fermant)

        

***
<p align="center"><a href="./rgxComma"><< rgxComma</a>     |     <a href="./rgxCloseParenthesis">rgxCloseParenthesis >></a></p>  