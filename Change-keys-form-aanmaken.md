```
const table = document.querySelector("table");
const changeKeysForm = document.getElementById("changeKeysForm");
const knownKeys = [];

// Maakt per vraag/key een tablerow aan met daarin de vraag/key, een meer info knop en een input
export async function makeChangeKeysForm(data) {
  changeKeysForm.classList.remove("hidden");
  const dataElement = data[0];
  for (let i = 0; i < Object.keys(dataElement).length; i++) {
    if (!knownKeys.includes(Object.keys(dataElement)[i])) {
      // Maakt de tabel row aan
      knownKeys.push(Object.keys(dataElement)[i]);
      const tablerow = document.createElement("tr");
      table.appendChild(tablerow);

      // Maakt de tabelvraag cel aan
      const keyNowTd = document.createElement("td");
      const keyNowP = document.createElement("p");
      keyNowP.textContent = Object.keys(dataElement)[i];
      keyNowTd.appendChild(keyNowP);
      tablerow.appendChild(keyNowTd);

      // Maakt de tabel meer info cel aan
      const moreInfo = document.createElement("td");
      const moreInfoDiv = document.createElement("div");
      moreInfoDiv.id = "moreInfo";
      moreInfo.appendChild(moreInfoDiv);
      tablerow.appendChild(moreInfo);

      // Maakt de tabel input cel aan
      const keyChangeTd = document.createElement("td");
      const keyChangeInput = document.createElement("input");
      keyChangeTd.appendChild(keyChangeInput);
      tablerow.appendChild(keyChangeTd);
    }
  }
}
```

Zodra je de data parsed verschijned er een formulier waarin je de keys kan veranderen. Hoe doe ik dat?

1. Het maakt hier per key een tabel rij aan met `let tablerow = document.createElement("tr"); table.appendChild(tablerow);`
1. Daarna voegt het een tabel cel toe voor de key. Dat is dus de label van het invulveld.
1. Daarna wordt nog een cel voor de meer info knop.
1. Daarna wordt nog een cel met het invulveld toegevoegd.
