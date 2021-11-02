```
// Voor elk ingevuld formulier worden de keys verandert
export async function changeKeys(data, event) {
  const removeKeys = [];
  await data.forEach((dataElement) => {
    for (let i = 0; i < Object.keys(dataElement).length; i++) {
      if (event.target[i]) {
        if (event.target[i].value) {
          let dataIndex = Object.keys(dataElement)[i];
          dataElement[event.target[i].value] = dataElement[dataIndex]; // Maakt een nieuw key:value pair aan met de nieuwe key en de oude value
          removeKeys.push(dataIndex);
          if (event.target[i].parentElement.previousElementSibling.previousElementSibling.children[0].textContent === dataIndex) {
            event.target[i].parentElement.previousElementSibling.previousElementSibling.children[0].textContent = event.target[i].value; // Verandert de oude key naar de nieuwe key in de tabel
          }
        }
      }
    }
  });

  // Als de nieuwe key:value pairs zijn aangemaakt worden de oude verwijderd. Dit gebeurt pas achteraf want anders krijg je errors.
  await data.forEach((dataElement) => {
    removeKeys.forEach((removeKey) => {
      delete dataElement[removeKey];
    });
  });
}
```

Hier vervang ik de keys in de dataset door de ingevulde dataset van de gebruiker. Hoe doe ik dat?

1. Als de gebruiker een andere key heeft ingevuld maak ik een nieuwe key aan met hetzelfde antwoord met `dataElement[event.target[i].value] = dataElement[dataIndex];` 
1. Daarna push ik de oude key naar de array removekeys waar ik zo op terug kom. 
1. Daarna verander ik de oude key in het formulier door de nieuwe key.
1. Daarna verwijder ik de oude keys weer uit de dataset met `delete dataElement[removeKey];` doormiddel van de removeKey array die ik eerder had aangemaakt. Dit moet pas achteraf gebeuren aangezien als je het meteen doet de index van de vragen verandert en je errors krijgt.