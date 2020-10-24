Les expressions régulières utilisées sont situées dans le fichier [regex.js](https://github.com/webaxones/spte/blob/master/regex.js)

Elles traitent les données en provenance de la constante `data` déclarée dans le fichier [data.js](https://github.com/webaxones/spte/blob/master/data.js)

Juste avant d’être traitées, les données sont échappées par la fonction `escapeRegExp` : 

```javascript
function escapeRegExp(data) {  
    return data.replace(/[-[\]{}()*+?.,\\^$|#\s]/gm, '\\$&');  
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

[rgxSpaceAfter](rgxSpaceAfter)  
sera modifiée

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
