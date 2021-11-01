```
async function asyncParseFunctions(dataElement, dataIndex) {
  if (hoofdletters.checked) await upperCaseFunc(dataElement, dataIndex);
  if (getallenBegin.checked) await stringToDigitFunc(dataElement, dataIndex);
  if (nietIngevuld.checked) await notAnswerdFunc(dataElement, dataIndex);
}

async function parseFunction() {
  await data.forEach((dataElement) => {
    for (let i = 0; i < Object.keys(dataElement).length; i++) {
      let dataIndex = Object.keys(dataElement)[i];
      asyncParseFunctions(dataElement, dataIndex);
    }
  });
}
```
Zodra de parseFunction wordt aangeroepen gaat hij per dataobject en dan per key: antwoord kijken of het opgeschoond moet worden. Door elke keer de functie's [upperCaseFunc](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Eerste-karakter-van-een-string-hoofdletter), [stringToDigitFunc](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Strings-omzetten-naar-de-nummers-die-erbij-horen) en [notAnswerdFunc](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Niet-ingevulde-antwoorden-vullen-met-niet-ingevuld). Hij checkt wel of je die daadwerkelijk wil veranderen door de checkboxes die in het formulier staan.


