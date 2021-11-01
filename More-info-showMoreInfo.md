```
export async function showMoreInfo(data, event) {
  event.target.classList.add("active");
  const question = event.target.parentElement.previousElementSibling.textContent;
  const counts = {};
  const answers = [];
  await data.forEach((dataElement) => {
    answers.push(dataElement[question]);
  });
  await answers.forEach((answer) => {
    counts[answer] = (counts[answer] || 0) + 1;
  });

  const countsUl = document.createElement("ul");
  for (let i = 0; i < Object.keys(counts).length; i++) {
    const countsLi = document.createElement("li");
    countsLi.textContent = `${Object.keys(counts)[i]}: ${Object.values(counts)[i]}`;
    countsUl.appendChild(countsLi);
  }

  event.target.parentElement.previousElementSibling.appendChild(countsUl);
}
```

Wat gebeurt hier?

1. Eerst draait hij het pijltje om met `event.target.classList.add("active");`
1. Daarna worden een aantal constanten aangemaakt die ik ga gebruiken
1. Daarna pakt hij elke antwoord die bij de vraag hoort en daarvan telt hij de hoeveelheid
1. Daarna maakt hij per antwoord een list item met daarin de antwoorden en hoevaak dat antwoord is neergezet.