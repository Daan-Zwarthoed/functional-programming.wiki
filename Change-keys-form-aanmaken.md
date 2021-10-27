```
const table = document.querySelector("table");
const changeKeysForm = document.getElementById("changeKeysForm");

let knownKeys = [];
export async function makeChangeKeysForm(data) {
  changeKeysForm.classList.remove("hidden");
  const dataElement = data[0];
  for (let i = 0; i < Object.keys(dataElement).length; i++) {
    if (!knownKeys.includes(Object.keys(dataElement)[i])) {
      knownKeys.push(Object.keys(dataElement)[i]);
      let tablerow = document.createElement("tr");
      table.appendChild(tablerow);

      let keyNowTd = document.createElement("td");
      keyNowTd.textContent = Object.keys(dataElement)[i];
      tablerow.appendChild(keyNowTd);

      let keyChangeTd = document.createElement("td");
      let keyChangeInput = document.createElement("input");
      keyChangeTd.appendChild(keyChangeInput);
      tablerow.appendChild(keyChangeTd);
    }
  }
}
```

Zodra je de data parsed verschijned er een formulier waarin je de keys kan veranderen. Hoe doe ik dat?

1. Het maakt hier per key een tabel rij aan met `let tablerow = document.createElement("tr"); table.appendChild(tablerow);`
1. Daarna voegt het een tabel kolom toe voor de key. Dat is dus de label van het invulveld.
1. Daarna wordt nog een kolom met het invulveld toegevoegd.
