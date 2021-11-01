```
parseForm.addEventListener("submit", async function (event) {
  event.preventDefault();
  data = JSON.parse(dataIn.value);
  makeChangeKeysForm(data);
  await parseFunction();
  dataOut.textContent = JSON.stringify(data);
});
```
Dit is voor het formulier om de data op te schonen. Dit slaat de data op in het data object en called dan de functie om het keys veranderen form te laten zien en called daarna de functie die de data gaat opschonen. Als dat opgeschoond is wordt het toegevoegd aan de data out textarea. 

```
changeKeysForm.addEventListener("submit", async function (event) {
  event.preventDefault();
  await changeKeys(data, event);
  emptyInputs(event);
  dataOut.textContent = JSON.stringify(data);
});
```
als je het formulier submit

```
table.addEventListener("click", function (event) {
  if (event.target.id === "moreInfo") {
    if (!event.target.classList.contains("active")) {
      showMoreInfo(data, event);
    } else {
      hideMoreInfo(event);
    }
  }
});
```

