````
// Maakt de eerste karakter van elke string een hoofdletter
export function upperCaseFunc(dataElement, dataIndex) {
  if (typeof dataElement[dataIndex] === "string") {
    dataElement[dataIndex] = dataElement[dataIndex].charAt(0).toUpperCase() + dataElement[dataIndex].slice(1); // Maakt van het antwoord de eerste karakater een hoofdletter
  }
}
````

Wat gebeurt hier? 

1. Eerst check ik of het antwoord (dataElement[dataIndex]) een string is als je een getal een hoofdletter een hoofdletter probeert te maken chrased je site.
1. Dan doormiddel van `dataElement[dataIndex].charAt(0).toUpperCase()` maak ik het eerste karakter een hoofdletter 
1. Hierbij voeg ik dan doormiddel van `dataElement[dataIndex].slice(1)` de rest van de string aan toe

