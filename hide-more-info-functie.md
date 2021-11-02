```
// De lijst met meer info wordt verwijdert
export function hideMoreInfo(event) {
  event.target.parentElement.previousElementSibling.children[1].remove(); // Verwijdert de lijst naast het pijltje
  event.target.classList.remove("active");
}
```
1. Met `event.target.parentElement.previousElementSibling.children[1].remove();` haalt hij de lijst met extra info weer weg
1. Daarna draait het pijltje dan weer om met `event.target.classList.remove("active");`