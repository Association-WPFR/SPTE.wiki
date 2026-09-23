Les expressions régulières sont situées dans le fichier [rules.js](https://github.com/Association-WPFR/SPTE/blob/main/utils/rules.js)

Elles traitent les données en provenance de la constante `data` déclarée dans ce même fichier (ancien fichier data.js fusionné dans rules.js depuis la migration WXT)

Juste avant d’être traitées, les données sont échappées par la fonction `escapeRegExp` : 

```javascript
function escapeRegExp(str) {  
    return str.replace(/[-[\]{}()*+?.,\\^$|#\s]/gm, '\\$&');  
}
```

[rgxBadWords](rgxBadWords)  
Détecte les mots déconseillés ou mal orthographiés.

[rgxSingleQuotes](rgxSingleQuotes)  
Détecte les apostrophes droites `'`

[rgxSlash](rgxSlash)  
Détecte la barre oblique (slash ou divisé) `/`

[rgxOpenHook](rgxOpenHook)  
Détecte le crochet ouvrant `[`

[rgxOpenParenthesis](rgxOpenParenthesis)  
Détecte la parenthèse ouvrante `(`

[rgxOpenBrace](rgxOpenBrace)  
Détecte l’accolade ouvrante `{`

[rgxEllipsis](rgxEllipsis)  
Détecte les 3 points `…`

[rgxPeriod](rgxPeriod)  
Détecte le point `.`

[rgxComma](rgxComma)  
Détecte la virgule `,`

[rgxCloseHook](rgxCloseHook)  
Détecte le crochet fermant `]`

[rgxCloseParenthesis](rgxCloseParenthesis)  
Détecte la parenthèse fermante `)`

[rgxCloseBrace](rgxCloseBrace)  
Détecte l’accolade fermante `}`

[rgxExclamationPoint](rgxExclamationPoint)  
Détecte le point d’exclamation `!`

[rgxPlusSign](rgxPlusSign)  
Détecte le signe plus `+`

[rgxQuestionMark](rgxQuestionMark)  
Détecte le point d’interrogation `?`

[rgxColon](rgxColon)  
Détecte les deux points `:`

[rgxSemiColon](rgxSemiColon)  
Détecte le point virgule `;`

[rgxClosingFrQuote](rgxClosingFrQuote)  
Détecte le guillemet français fermant `»`

[rgxOpenFrQuote](rgxOpenFrQuote)  
Détecte le guillemet français ouvrant `«`
