```
// Fetched de populaire nummers van de wereld
export function getPopularTracksWorld() {
  return axios
    .request(`http://ws.audioscrobbler.com/2.0/?method=chart.gettoptracks&limit=1000&api_key=424df88f98fb9a993131121f6457c381&format=json`)
    .then(function (response) {
      let tracks = response.data.tracks.track;
      // sorteert de nummers op hoeveelheid listeners
      tracks.sort((a, b) => {
        return b.listeners - a.listeners;
      });
      return tracks.slice(0, 50);
    })
    .catch(function (error) {
      console.error(error);
    });
}

// Fetched de populaire artiesten van de wereld
export function getPopularArtistsWorld() {
  return axios
    .request(`http://ws.audioscrobbler.com/2.0/?method=chart.gettopartists&limit=1000&api_key=424df88f98fb9a993131121f6457c381&format=json`)
    .then(function (response) {
      let artists = response.data.artists.artist;
      // sorteert de artiesten op hoeveelheid listeners
      artists.sort((a, b) => {
        return b.listeners - a.listeners;
      });
      return artists.slice(0, 50);
    })
    .catch(function (error) {
      console.error(error);
    });
}
```

Hier haalt hij alle nummers en artiesten op uit de wereld. Het enige probleem is dat die niet op volgorde staan. Ik zorg dat ze dus wel op volgerde staan door gebruik te maken van:
```
artists.sort((a, b) => {
  return b.listeners - a.listeners;
});
```
daarna return ik `artists.slice(0, 50);` om alleen maar de bovenste 50 artiesten op te sturen