### Deux points `:`  
  
```javascript
const rgxColon = new RegExp(`(?<! |&lt;.*?|hh|mm|aaaa|\\d{1}|\\d{2})${data.colon}(?! |\\/{2}|\\d{3}|\\-\\) |\\-\\) |\\-\\)$|\\) |\\) |\\)$)|(?<!&lt;.*?|hh|mm|aaaa|\\d{1}|\\d{2})${data.colon}(?! |\\/{2}|\\d{3}|\\-\\) |\\-\\) |\\-\\)$|\\) |\\) |\\)$|$)`, 'gmi');
```
(Les caractères 34, 115, 133, 224 et 242 sont des espaces insécables)  



**Regex générée :**  
```
/(?<! |&lt;.*?|hh|mm|aaaa|\d{1}|\d{2}):(?! |\/{2}|\d{3}|\-\) |\-\) |\-\)$|\) |\) |\)$)|(?<!&lt;.*?|hh|mm|aaaa|\d{1}|\d{2}):(?! |\/{2}|\d{3}|\-\) |\-\) |\-\)$|\) |\) |\)$|$)/gim
```  

**Règle typographique :**  
Une espace insécable avant, une espace après.  

**Détecte :**  
* Deux points `:` non précédés par une espace insécable  
    **Exceptions :**  
    * s’ils sont précédés par la chaîne `&lt;` (`<`) suivie de n’importe quels caractères exceptée une nouvelle ligne   
    **Ex :** `&lt;code style="font-size:` (``<code style="font-size:``)    
    * s’ils sont précédés par la chaîne `hh`   
    **Ex :** `hh:mm`        
    * s’ils sont précédés par la chaîne `mm`   
    **Ex :** `mm:ss`        
    * s’ils sont précédés par la chaîne `aaaa`   
    **Ex :** `aaaa:mm`        
    * s’ils sont précédés par 1 chiffre   
    **Ex :** `4:00`        
    * s’ils sont précédés par 2 chiffres   
    **Ex :** `14:30`        
###
* ou un point d’interrogation non suivi par une espace  
    **Exceptions :**
    * s’il est précédé par une barre oblique `/`   
    **Ex :** `/?var`    
    * s’il est précédé par la chaîne `.php`   
    **Ex :** `index.php?var`        
    * s’il est précédé par une barre oblique suivie de lettres, de chiffres, de tirets, de dièses, de points, de soulignés   
    **Ex :** `/page?name`        
    * s’il débute la chaîne   
    * s’il termine la chaîne    

        
  
  
***
<p align="center"><a href="./rgxQuestionMark"><< rgxQuestionMark</a>     |     <a href="./rgxSemiColon">rgxSemiColon >></a></p> 