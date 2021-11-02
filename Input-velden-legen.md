```
// Loopt door alle inputs en leegt de value
export function emptyInputs(event) {
  for (let i = 0; i < event.target.length; i++) {
    if (event.target[i]) {
      event.target[i].value = "";
    }
  }
}
```

Hier leeg ik alle velden door erdoorheen te loopen en dan de velden 1 voor 1 te legen doormiddel van `event.target[i].value = "";`