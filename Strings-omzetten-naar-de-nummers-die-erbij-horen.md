```
// Als het eerste karakter een getal is en het tweede een letter dan wordt het antwoord omgezet naar alleen dat nummer
export function stringToDigitFunc(dataElement, dataIndex) {
  if (typeof dataElement[dataIndex] === "string") {
    if (!isNaN(dataElement[dataIndex].charAt(0))) {
      if (isNaN(dataElement[dataIndex].charAt(1))) {
        dataElement[dataIndex] = parseInt(dataElement[dataIndex].charAt(0)); // Verandert de string naar alleen maar het eerste nummer
      }
    }
  }
}
```

Wat gebeurt hier?

1. Ik check eerst of het een string anders krijg je errors aangezien charAt() niet op getallen kan.
1. Daarna check ik doormiddel van `!isNaN(dataElement[dataIndex].charAt(0))` of het eerste karakter een getal is en daarna check ik of het 2de karakter niet een getal is om te voorkomen dat bij bijvoorbeeld datums de hele datum wordt verwijderd. 
1. Als dat allemaal waar is dan maak ik het antwoord naar het getal aan het begin van de zin en parse ik het naar een nummer doormiddel van `parseInt(dataElement[dataIndex].charAt(0))`