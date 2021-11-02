```
// Als het antwoord leeg is wordt er niet ingevuld van gemaakt.
export function notAnswerdFunc(dataElement, dataIndex) {
  if (dataElement[dataIndex] === "") {
    dataElement[dataIndex] = "Niet ingevuld";
  }
}
```

Wat gebeurd hier?

1. Eerst check ik of het antwoord niet is ingevuld doormiddel van `if (dataElement[dataIndex] === "")`
1. Als dat waar is maak ik het Niet ingevuld doormiddel van `dataElement[dataIndex] = "Niet ingevuld";`