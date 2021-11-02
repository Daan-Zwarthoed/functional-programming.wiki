```
parseForm.addEventListener("submit", async function (event) {
  event.preventDefault();
  data = JSON.parse(dataIn.value); // Maakt data object data uit de dataIn textarea
  makeChangeKeysForm(data); // Laat het changekeysform zien
  await parseFunction(); // Schoont de data op
  dataOut.textContent = JSON.stringify(data); // Maakt dataOut textarea het opgeschoonde data object
});
```
Dit is voor het formulier om de data op te schonen. Dit slaat de data op in het data object en called dan de functie om het keys veranderen form te laten zien en called daarna de functie die de data gaat opschonen. ([Lees hier meer](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Eerste-karakter-van-een-string-hoofdletter))
Als dat opgeschoond is wordt het toegevoegd aan de data out textarea. 

```
changeKeysForm.addEventListener("submit", async function (event) {
  event.preventDefault();
  emptyInputs(event); // Leegt de inputs
  await changeKeys(data, event); // Verandert de keys voor elk antwoord
  dataOut.textContent = JSON.stringify(data); // Maakt dataOut textarea het data object met nieuwe keys
});
```
als je het formulier submit wordt de keys veranderdt. ([Lees hier meer](https://github.com/Daan-Zwarthoed/functional-programming/wiki/verander-de-keys-in-de-dataset)) en de inputs worden geleegd. ([Lees hier meer](https://github.com/Daan-Zwarthoed/functional-programming/wiki/Input-velden-legen)). Daarna wordt de dataset met de veranderde keys toegevoegd aan de data out textarea.

```
table.addEventListener("click", function (event) {
  if (event.target.id === "moreInfo") {
    if (!event.target.classList.contains("active")) {
      showMoreInfo(data, event); // Laat meer info zien
    } else {
      hideMoreInfo(event); // Haalt meer info weg
    }
  }
});
```
Dit is de eventlistener die kijkt of er meer informatie gelaten zien moet worden. Het kijkt eerst of waarop geklikt wordt het meer info pijltje is en kijk dan of het al actief is. Als het nog niet actief is [laat het meer info zien](https://github.com/Daan-Zwarthoed/functional-programming/wiki/More-info-showMoreInfo). Als het wel actief is [haalt hij het weg](https://github.com/Daan-Zwarthoed/functional-programming/wiki/hide-more-info-functie)

