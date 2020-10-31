### Points de suspension `…`  

```javascript
const rgxEllipsis = new RegExp(`(?<=[ | ])[${data.ellipsis}]|[${data.ellipsis}](?=[a-zÀ-ú]|[0-9]| $| $)`, 'gmi');
```
(Les caractères 40 et 98 sont des espaces insécables)
  
      
      
**Regex générée :**  
```
/(?<=[ | ])[…]|[…](?=[a-zÀ-ú]|[0-9]| $| $)/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* des points de suspension `…` non précédés par une espace sécable ou insécable  
* ou des points de suspension `…` suivis par des lettres ou des chiffres ou une espace finale sécable ou insécable  
     
  
***
<p align="center"><a href="./rgxOpenBrace"><< rgxOpenBrace</a>     |     <a href="./rgxPeriod">rgxPeriod >></a></p>  
