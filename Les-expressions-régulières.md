Les expressions régulières utilisées sont situées dans le fichier [regex.js](https://github.com/webaxones/spte/blob/master/regex.js)

Elles traitent les données en provenance de la constante `data` déclarée dans le fichier [data.js](https://github.com/webaxones/spte/blob/master/data.js)

Juste avant d’être traitées, les données sont échappées par la fonction `escapeRegExp` : 

```javascript
function escapeRegExp(data) {  
    return data.replace(/[-[\]{}()*+?.,\\^$|#\s]/gm, '\\$&');  
}
```

[rgxBadWords](rgxBadWords)  
Surligne les mots déconseillés ou mal orthographiés.

[rgxSingleQuotes](rgxSingleQuotes)  
Surligne les apostrophes droites.

[rgxSlash](rgxSlash)

[rgxOpenHook](rgxOpenHook)

[rgxOpenParenthesis](rgxOpenParenthesis)

[rgxOpenBrace](rgxOpenBrace)

[rgxSpaceAfter](rgxSpaceAfter)

[rgxPeriod](rgxPeriod)

[rgxComma](rgxComma)

[rgxCloseHook](rgxCloseHook)

[rgxCloseParenthesis](rgxCloseParenthesis)

[rgxCloseBrace](rgxCloseBrace)

[rgxExclamationPoint](rgxExclamationPoint)

[rgxQuestionMark](rgxQuestionMark)

[rgxSemiColon](rgxSemiColon)

[rgxClosingFrQuote](rgxClosingFrQuote)

[rgxOpenFrQuote](rgxOpenFrQuote)
