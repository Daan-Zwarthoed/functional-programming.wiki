```
// Called alle cleanup functies na het checken of ze gebruikt moeten worden
function asyncParseFunctions(dataElement, dataIndex) {
  if (hoofdletters.checked) upperCaseFunc(dataElement, dataIndex);
  if (getallenBegin.checked) stringToDigitFunc(dataElement, dataIndex);
  if (nietIngevuld.checked) notAnswerdFunc(dataElement, dataIndex);
}

// Loopt door elk antwoord en maakt ze schoon
async function parseFunction() {
  await data.forEach((dataElement) => {
    for (let i = 0; i < Object.keys(dataElement).length; i++) {
      const dataIndex = Object.keys(dataElement)[i];
      asyncParseFunctions(dataElement, dataIndex);
    }
  });
}
```
Zodra de parseFunction wordt aangeroepen gaat hij per dataobject en dan per key: antwoord kijken of het opgeschoond moet worden. Door elke keer de functie's [upperCaseFunc](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Eerste-karakter-van-een-string-hoofdletter), [stringToDigitFunc](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Strings-omzetten-naar-de-nummers-die-erbij-horen) en [notAnswerdFunc](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Niet-ingevulde-antwoorden-vullen-met-niet-ingevuld). Hij checkt wel of je die daadwerkelijk wil veranderen door de checkboxes die in het formulier staan.


