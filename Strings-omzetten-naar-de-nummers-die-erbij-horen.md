```
const charCodeZero = "0".charCodeAt(0);
const charCodeNine = "9".charCodeAt(0);

function isDigit(s) {
  return (
    s.length == 1 &&
    s.charCodeAt(0) >= charCodeZero &&
    s.charCodeAt(0) <= charCodeNine
  );
}

export async function stringToDigitFunc(dataElement, dataIndex) {
  if (typeof dataElement[dataIndex] === "string") {
    if (isDigit(dataElement[dataIndex].charAt(0))) {
      if (!isDigit(dataElement[dataIndex].charAt(1))) {
        dataElement[dataIndex] = parseInt(dataElement[dataIndex].charAt(0));
      }
    }
  }
```

Wat gebeurt hier?

1. Ik check eerst of het een string anders krijg je errors aangezien charAt() niet op getallen kan.
1. Daarna check ik doormiddel van `isDigit(dataElement[dataIndex].charAt(0))` en de functie die bovenaan staat of het eerste karakter een getal is en daarna check ik of het 2de karakter niet een getal is om te voorkomen dat bij bijvoorbeeld datums de hele datum wordt verwijderd. 
1. Als dat allemaal waar is dan maak ik het antwoord naar het getal aan het begin van de zin en parse ik het naar een nummer doormiddel van `parseInt(dataElement[dataIndex].charAt(0))`