### Point `.`  

```javascript
const rgxPeriod = new RegExp(`(?<= | )\\${data.period}(?!${fileExtensions})|(?<![a-zÀ-ú0-9\\${data.period}]*?)\\${data.period}(?=[a-zÀ-ú0-9])|\\${data.period}( $| $)`, 'gmi');
```
(Les caractères 37 et 163 sont des espaces insécables)
  
  
      
      
**Regex générée :**  
```
/(?<= | )\.(?!avi|bak|bat|bin|bmp|css|csv|doc|docx|eot|exe|gif|htaccess|html|ico|jpg|jpeg|js|log|maintenance|mail|mo|mov|mp3|mp4|mpeg|pdf|php|po|pot|png|ppt|psd|ods|rar|rtf|svg|sql|tar|gz|tiff|tif|ttf|txt|vcf|wav|woff|xls|xlsx|xml|zip)|(?<![a-zÀ-ú0-9\.]*?)\.(?=[a-zÀ-ú0-9])|\.( $| $)/gim
```  


**Règle typographique :**  
Pas d’espace avant, une espace après.  

**Détecte :**  
* un point `.` non précédé par une espace sécable ou insécable  

    **Exceptions :**
    * si il est suivi par une extension listée dans [fileExtensions](https://github.com/webaxones/spte/blob/master/data.js#L90)   
    **Ex :** `.zip`  

* ou un point suivi des chiffres ou des lettres

    **Exceptions :**
    * si il est précédé par des lettres, des chiffres ou des points (cas 1 mais sans les exceptions)    
    **Ex :** `https://sous.domaine.org`  

* ou un point suivi d’une espace finale sécable ou insécable     
      
  
***
<p align="center"><a href="./rgxEllipsis"><< rgxEllipsis</a>     |     <a href="./rgxComma">rgxComma >></a></p>  